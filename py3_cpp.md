# Port to Python 3: C++ Part

The port of this library to Python 3 has been made with the help of the following links:
* [Porting Extension Modules to Python 3](http://docs.python.org/3/howto/cporting.html) (official documentation)
* [Migrating C extensions](http://python3porting.com/cextensions.html) (Porting to Python 3 - The Book Site)

## Module initialization

In Python 3, a C module is registered when the interpreter calls its ``PyInit_<module_name>`` method.
It returns a ``PyObject`` created with ``PyModule_Create``, which describes the module.

The original ``init_jpype()`` method from ``jpype_python.cpp`` has been updated accordingly:
```c++
PyMODINIT_FUNC PyInit__jpype(void)
{
     Py_Initialize();
     PyEval_InitThreads();

     static struct PyModuleDef moduledef = {
            PyModuleDef_HEAD_INIT,

            "_jpype",                          /* m_name */
            "jPype: Java <-> Python wrapper",  /* m_doc */
            -1,                                /* m_size */
            jpype_methods,                     /* m_methods */
            /* Default values ... */
     };

     PyObject* module = PyModule_Create(&moduledef);
     Py_INCREF(module);
     hostEnv = new PythonHostEnvironment();

     JPEnv::init(hostEnv);

     PyJPMonitor::initType(module);
     PyJPMethod::initType(module);
     PyJPBoundMethod::initType(module);
     PyJPClass::initType(module);
     PyJPField::initType(module);

     return module;
}
```

## Removal of PyInt

In Python 3, ``int`` and ``long`` types have merged: only ``long`` has been kept.
All methods prefixed with ``PyInt_`` must be replaced by their ``PyLong_`` equivalent.

In order to keep some consistency with the behaviour of the Python 2 version of JPype, Python 3 long integers will be converted to ``java.lang.Integer`` in Java.

These changes are mostly applied in the ``pythonenv.cpp`` file.

## Removal of PyString

While it was possible to use ``str`` and ``unicode`` types the same way in Python 2, their Python 3 equivalents, ``bytes`` and ``str``, are incompatible.

As JPype uses utility methods based on the internal ``JPyString`` class to convert Python strings to C++ ones, only a few part of the code had to be rewritten.
Methods prefixed with ``PyString_`` have been replaced by their ``PyBytes_`` equivalent.

C++ string have to be converted to ``str`` Python type, i.e. to ``PyUnicode`` type.

``JPyString::asString`` and ``JPyString::fromString`` methods have been updated to handle the conversion between ``PyUnicode`` and ``PyBytes`` types:

* ``PyUnicode`` to ``PyBytes``:
```c++
PyObject* bytes = PyUnicode_AsEncodedString(obj, "UTF-8", "strict");
```
* ``PyBytes`` to ``PyUnicode``:
```c++
PyObject* unicode = PyUnicode_FromEncodedObject(bytes, "UTF-8", "strict")
```

Most of those changes have been applied to the ``pythonenv.cpp`` file.

## PyCapsule replaces PyCObject

JPype uses the PyCObject API to store some of its structures.
This API has been replaced by PyCapsule since Python 3.1.

To simplify the development of module for Python 2.7 and 3.0, the Python documentation provides a file, [capsulethunk.h](http://hg.python.org/cpython/file/3.3/Doc/includes/capsulethunk.h), simulating the PyCapsule API using PyCObject.

All the files of JPype using the PyCObject API have been modified to use PyCapsule.

The majors changes between those APIs are:
* PyCapsule associates a name (``char*``) to the capsule, instead of a pointer (``void*``) in PyCObject. Because JPype was only associating names to PyCObject, those changes were very easy.

* PyCapsule uses the name associated to the stored pointer in order to retrieve the latter. A ``CAPSULE_EXTRACT`` macro has been defined to simplify this operation. It has been added to the ``jpype_python.h`` file:
```c++
// Utility module to hide PyCObject_type API change
#include "capsulethunk.h"
#define CAPSULE_EXTRACT(obj) PyCapsule_GetPointer(obj, PyCapsule_GetName(obj))
```

* The destructors associated to PyCapsules takes the ``PyObject`` representing the capsule as parameter: it is necessary to extract the stored pointer with ``CAPSULE_EXTRACT``. In the PyCObject API, it was the stored pointer which was directly given to the destructor.

## Enhancements

### Exceptions

The ``PythonException`` class, which propagates a Python exception to Java, now generates an error message, containing:
* the type of error, e.g. ``TypeError``
* the description of the error, i.e. the equivalent of ``str(ex)``

That way, it's easier to find out the source of the exception.

* File ``pythonenv.h``, around line 30
```c++
/**
 * Exception wrapper for python-generated exceptions
 */
class PythonException : public HostException
{
public :
     PythonException();
     PythonException(PythonException& ex);

     virtual ~PythonException();

     virtual string getMessage();

     bool isJavaException();
     PyObject* getJavaException();

public :
     PyObject* m_ExceptionClass;
     PyObject* m_ExceptionValue;
};
```

* File ``pythonenv.cpp`` (added)
```c++
string PythonException::getMessage()
{
     string message = "";

     // Exception class name
     PyObject* className = JPyObject::getAttrString(m_ExceptionClass, "__name__");
     message += JPyString::asString(className);
     Py_DECREF(className);

     // Exception value
     if(m_ExceptionValue)
     {
          // Convert the exception value to string
          PyObject* pyStrValue = PyObject_Str(m_ExceptionValue);
          if(pyStrValue)
          {
               message += ": " + JPyString::asString(pyStrValue);
               Py_DECREF(pyStrValue);
          }
     }

     return message;
}
```

* File ``jp_proxy.cpp``, around line 123
```c++
// ...
catch(HostException* ex)
{
     JPEnv::getHost()->clearError();
     if (JPEnv::getHost()->isJavaException(ex))
     {
          JPCleaner cleaner;
          HostRef* javaExcRef = JPEnv::getHost()->getJavaException(ex);
          JPObject* javaExc = JPEnv::getHost()->asObject(javaExcRef);
          cleaner.add(javaExcRef);
          jobject obj = javaExc->getObject();
          cleaner.addLocal(obj);
          JPEnv::getJava()->Throw((jthrowable)obj);
     }
     else
     {
          // Prepare a message
          string message = "Python exception thrown: ";
          message += ex->getMessage();

          JPEnv::getJava()->ThrowNew(JPJni::s_RuntimeExceptionClass, message.c_str());
     }
}
// ...
```