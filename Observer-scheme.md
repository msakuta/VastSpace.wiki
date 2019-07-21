Observer scheme is a data model to manage references between objects in memory. The closest concept in C++ is `shared_ptr` and `weak_ptr`. Boost library also has them (in fact, standard C++ adopted them in C++11). However, since we started developing VastSpace before C++11, we have developed something similar but our own implementation.

Our implementation has a feature called events. Events are similar to that of other frameworks such as Windows API.

The base class of all observers is as simple as this (you can find the definition with
full comments in `include/Observable.h`):

```C++
class EXPORT Observer{
public:
	virtual bool unlink(const Observable *o);
	virtual bool handleEvent(const Observable *o, ObserveEvent &e);
};
```

The Observer class has two virtual functions, i.e.

* unlink -- Forgets about an Observable.
* handleEvent -- Handles an event coming from an Observable.

Observer works with another class, which is the subject of the observation.
We call it Observable in this application.

```C++
class EXPORT Observable{
public:
	typedef std::map<Observer*, int> ObserverList;
	~Observable();
	void addObserver(Observer *)const;
	void removeObserver(Observer *)const;
	void addWeakPtr(WeakPtrBase *)const;
	void removeWeakPtr(WeakPtrBase *)const;
	void notifyEvent(ObserveEvent &e)const;
protected:
	mutable ObserverList observers;
};
```

The Observable has complete list of who is observing it.
Whenever something happens, it will be notified to all the observers via an event or `unlink`.

This is very different from `std::shared_ptr`.
The `shared_ptr` merely contains reference count and deletes itself when the count becomes 0.
The object is alive as long as any reference to it remains.
However, Observable is explicity owned by someone and its end of lifetime is notified to all the
observers to give opportunities to mourn.

In this sense, `weak_ptr` is more similar, but it also works differently.
When an object referenced to by a `weak_ptr` dies, that event is not notified to all the weak pointers.
Instead, the dead object's control block is left in memory (the control block is typically very small).
Next time a weak pointer wants to see the content of referenced object, it will check the reference count
in the control block.
If it is set to 0, the pointer considers it's dead.
(For details on how `shared_ptr` and `weak_ptr` work, see Effective Modern C++ by Scott Meyers.)
