
Introduction
------------

In a usual approach, an object is represented by a class (ex: an Image),
and this class contains all functionalities working on this object (reading,
writing, visualization, image analysis, etc). When the functionalities grow-up,
management becomes harder: SOUP dependencies, number of
functions/sub-functions, documentation, etc.

To make code source management easier, the FW4SPL architecture splits data and
their functionalities in different file and libraries. It is our Object-Service
concept. An object class contains only a data. A Service class represents one
functionality and it is always associated to an object.

Object
-------

Thus, objects represent data which are manipulated in the framework. An object
can be a simple data (boolean, integer, string, etc), a advanced data (image,
mesh, video, patient, etc) but also a container (vector, map, etc).  These
types can be independent of the input data format. For example, an image could
be as various as a Jpeg or a Dicom image.

These object classes contain only the data and propose only their getter/setter
methods (not other functionalities).

For instance, the ``Image`` object:

- contains a buffer pointer, a buffer size, an image dimension and an image
  origin,
- has public setter/getter methods to access to these fields,
- doesn't have any methods like read or write a buffer

The ``fwData`` library contains all usual simple and advanced data. It
is the main data library of FW4SPL. There is also the ``fwMedData`` library
which contains several structures to store medical data. A data list with a
brief description is available in the appendixes.

Create a data
~~~~~~~~~~~~~

To create a new data in this architecture, a new class must be created as
described below.

In the header file (MyData.hpp) :

.. code:: cpp

    class MyData : public ::fwData::Object
    {

    public :
        fwCoreClassDefinitionsWithFactoryMacro( (MyData)(::fwData::Object),
            (()), ::fwData::factory::New< MyData >) ;


        // Private constructor, required for data factory
        MyData(::fwData::Object::Key key);

        /// Destructor, required for all data
        virtual ~MyData();

        /// Defines shallow copy, required for all data
        void shallowCopy( const Object::csptr& _source );

        /// Defines deep copy, required for all data
        void cachedDeepCopy(const Object::csptr& _source,
                                DeepCopyCacheType &cache);

        /// Macro to define easily setParamater and getParameter methods
        fwDataGetSetMacro(Parameter, double);

    protected :

        // A class parameter (the prefix m_attr is important)
        double m_attrParameter;

    };

In source file (MyData.cpp), this line must be also added to declare
``MyClass`` as a data of the framework architecture :

.. code:: cpp

    fwDataRegisterMacro( MyData );

Service
-------

A service represents a functionality which uses or modifies a data. A service
is always associated to a data. For example, an image data can have a reader
service, a writer service, a visualization service or a processing operator.

Service type
~~~~~~~~~~~~

Some service categories exist in FW4SPL. These categories are called *service
types* and are represented by an abstract class. The basic service types are :

- ``io::IReader`` : base interface for reader services.
- ``io::IWriter`` : base interface for writer services.
- ``fwGui::IActionSrv`` : base interface to manage action from a button or a
  menu in the GUI.
- ``gui::editor::IEditor`` :  base interface to create new widget in the GUI.
- ``fwRender::IRender`` : base interface to create new visualization widgets in
  the GUI.
- ``fwServices::IController`` : Does nothing particularly, can be considered as
  a default service type to be implemented by unclassified services.

All services require a type association and thus must inherit from an abstract
type service.

Service methods
~~~~~~~~~~~~~~~

Several methods exist to manipulate a service. The main methods are:
``configure``, ``start``, ``stop``, ``update`` and ``receive``.

- ``configure`` method is used to define the service parameters and analyse its
  configuration. For example, this method is used to configure an image file
  path on filesystem for an image reader service.
- ``start`` method is used to initialize and launch the service (be careful,
  starting and instantiating a service doesn't mean the same thing. For
  example, for a visualization service, the ``start`` method instanciate all GUI
  widgets necessary to visualize the data but the service is itself
  instanciated before.)
- ``stop`` method is used to stop the service. For example, for a visualization
  service, this method detachs and destroys all GUI widgets previously
  instanciated earlier in the ``start`` method.
- ``update`` method is called to do an action on the data associated to the
  service. For example, for an image reader service, the service reads the
  image, converts and loads it into the associated data.
- ``receive`` is called when service associated object is modified. The method
  parameter contains all information about this modification. For example,
  after an image object update has been realized by an image reader service,
  the associated image visualization service is notified that the image buffer
  has been modified and refresh the view.

This method is mandatory, but can be empty. The reason is that some services do
not need a start/stop process, an update process or to listen to object
modifications.

Service states
~~~~~~~~~~~~~~

These methods must respect a call order. For example, it is not possible to
stop a service before having started it. To secure the process, a state machine
has been implemented and control the method call order. The usual call order to
manage a service is :

.. code:: cpp

    MyData::sptr myData = MyData::New();
    MyService::sptr mySrv = MyService::New();
    mySrv->setObject(myData);

    mySrv->setConfiguration( ... ); // set parameters
    mySrv->configure(); // check parameters
    mySrv->start(); // start the service
    mySrv->update(); // update the service
    mySrv->stop(); // stop the service


Create a service
~~~~~~~~~~~~~~~~

To create a new service in this architecture, a new class must be created as
described below.

In the header file (MyService.hpp) :

.. code:: cpp

    class MyService : public AbstractServiceType
    {
    public :

        // Macro to define few important parameters/functions
        // used by the architecture
        fwCoreServiceClassDefinitionsMacro((MyService)(AbstractServiceType));

        // Service constructor
        MyService() throw() ;

        // Service destructor.
        virtual ~MyService() throw() ;

    protected:

        // To configure the service
        void configuring() throw(fwTools::Failed);

        // To start the service
        void starting() throw(::fwTools::Failed);

        // To stop the service
        void stopping() throw(::fwTools::Failed);

        // To receive notification about object modification
        void receiving( CSPTR(::fwServices::ObjectMsg) _msg )
                        throw(::fwTools::Failed);

        // To update the service
        void updating() throw(::fwTools::Failed);
    };

In source file (MyService.cpp), this line must be also added to declare
``MyService`` as a service of the framework architecture :

.. code:: cpp

    fwServicesRegisterMacro( AbstractServiceType, MyService, MyData );

.. note::
    When a new service is created, the following functions must be overloaded
    from IService class : ``configuring``, ``starting``, ``stopping``,
    ``receiving`` and ``updating``.  The top level functions from IService
    class tests the service's state before any call to the redefined method.

Object and service factories
----------------------------

To instantiate an object or a service, the architecture require the use of a
factory system. In class-based programming, the factory method pattern is a
creational pattern which uses factory methods to deal with the problem of
creating classes without specifying the exact class that will be created. This
is done by creating classes via a factory method, which is either specified in
an interface (abstract class) and implemented in implementing classes (concrete
classes); or implemented in a base class (optionally as a template method),
which can be overridden when inherited in derived classes; rather than by a
constructor.

Object factory
~~~~~~~~~~~~~~

The ``fwData`` library proposes a factory to register and create all objects.
The registration is managed by two macros :

.. code:: cpp

    // in .hpp file
    fwCoreClassDefinitionsWithFactoryMacro( (MyData)(::fwData::Object),
        (()), ::fwData::factory::New< MyData >) ;

    // in .cpp file
    fwDataRegisterMacro( MyData );

Thus, there are only two ways to build a data in the framework:

.. code:: cpp

    // Direct creation
    MyData::sptr obj = MyData::New();

    // Factory creation (here obj is an object of type
    // MyData, it is possible to cast it)
    ::fwData::Object::sptr obj = ::fwData::factory::New("MyData");

Service factory
~~~~~~~~~~~~~~~

The ``fwService`` library proposes a factory to register and create all
services. The registration is managed by two macros :

.. code:: cpp

    // in .hpp file
    fwCoreServiceClassDefinitionsMacro ((MyService)(AbstractServiceType));

    // in .cpp file
    fwServicesRegisterMacro( AbstractServiceType, MyService, MyData );

Thus, there is only one way to build a service in the framework:

.. code:: cpp

    ::fwServices::registry::ServiceFactory::sptr srvFactory
            = ::fwServices::registry::ServiceFactory::getDefault();

    // Factory creation (here srv is a service of type MyService,
    // it is possible to cast it)
    ::fwServices::IService::sptr srv = srvFactory->create("MyService");

Object-Service registry
-----------------------

The architecture of FW4SPL is very generic thanks to:

- abstract classes ``fwData::Object`` and ``fwService::IService``.
- both factory system

In an application, the problem is to manage the life cycle of a large number of
object instances and their services.  This problem is solved by the class
``fwServices::registry::ObjectService`` which maintains the relationship
between objects and services. This class concept is very simple :

.. code:: cpp

    // OSR is a singleton
    class ObjectService
    {
      // relation map beetwen an object and his associated services
      map < Object *, vec < IService > > osr ;

      // Associates a service to an object
      // manages in the function the association: srv->setObject(obj);
      void registerService ( Object * obj , IService * srv );

      // Dissociates a service to his object
      void unregisterService ( IService * srv );

      // ...
    }

    // Some helpers exist : below, add method is used to combine
    // factory system with service registration
    ::fwServices::IService::sptr add(::fwData::Object::sptr obj,
            std::string serviceType, std::string _implementationId)

This registry manages all objects and services of the system and guarantees
that an object cannot be destroyed if some services are still working on it.

Source code example
-------------------

As a conclusion, the generic object-service concept is illustrated with this
example:

.. code:: cpp

    // Create an object
    ::fwData::Object::sptr obj = ::fwData::factory::New("::fwData::Image");

    // Create a reader and a view for this object
    ::fwServices::IService::sptr reader
        = ::fwServices::add(obj, "::io::IReader", "MyCustomImageReader");
    ::fwServices::IService::sptr view
        = ::fwServices::add(obj, "::fwRender::IRender", "MyCustomImageView");

    // Configure and start services
    reader->setConfiguration ( /* ... */ );
    reader->configure();
    reader->start();

    view->setConfiguration ( /* ... */ );
    view->configure();
    view->start();

    // Execute services
    reader->update(); // Read image on filesystem
    view->update(); // Refresh visualization with the new image buffer

    // Stop services
    reader->stop();
    view->stop();

    // Destroy services
    ::fwServices::registry::ObjectService::unregisterService(reader);
    ::fwServices::registry::ObjectService::unregisterService(view);

This example represents the code to create a small application to read an image
and visualize it. You can easily transform this code to build an application
which reads and displays a 3D mesh by changing object and services
implementation strings only.
