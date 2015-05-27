## Service Providers in Skinware

In the [[previous page in this tutorial | 1-All-About-Services]], writer threads were introduced, which are the means
for providing data in Skinware.  In this page, some of the relevant parts of the API are shown.  This is not an
exhaustive list of available API.

### Starting up Skinware

Before using Skinware, it needs to be set up using `skin_init()` and in the end, cleaned up using `skin_free()`.
Please see details in [[this small page | Startup]].

### Declaring a Service to Skinware

Before declaring a service to Skinware, the application may want to inspect the robot skin first.  This is a likely step
as the service would need to indicate the amount of data it provides.  To acquire sensor data and inspect the robot
skin, see the [[tutorial on user applications | Applications]].

Once the application has enough information regarding the service it wants to provide, it can use the
`skin_service_add()` function.  Here is the function prototype and a sample usage:


    struct skin_writer *skin_service_add(struct skin *skin,
                                         const struct skin_writer_attr *attr,
                                         const urt_task_attr *task_attr,
                                         const struct skin_writer_callbacks *callbacks);


    skin_service_add(skin,
                     &(struct skin_writer_attr){
                         .buffer_size = DATA_SIZE,
                         .name = "SRV",
                      },
                     &(urt_task_attr){
                         .period = 1000000000 / acquisition_rate,
                      },
                     &(struct skin_writer_callbacks){
                         .write = service_write,
                         .user_data = data,
                      });

> **Advanced Tip**
>
> The prototype of `skin_service_add` is in fact the following:
>
>     struct skin_writer *skin_service_add(struct skin *skin,
>                                          const struct skin_writer_attr *attr,
>                                          const urt_task_attr *task_attr,
>                                          const struct skin_writer_callbacks *callbacks,
>                                          int *error, ...);
>
> With a bit of macro magic, the last parameter (`error`) is made optional and defaults to `NULL`.  If provided, it will
> return the reason why the function has failed, it if fails.  The same mechanism is used with `skin_init()`.

In the above example, the following information is provided by the service to Skinware:

- The size of service data,
- The name of the service,
- The period with which data is provided.  If the period is 0, the writer is created in sporadic mode,
- Callback that actually provides the data.  A user defined pointer is taken as well to be given to the callback to
  avoid having to use global variables.

The call to `skin_service_add()` may look complicated, but that's because there are other parameters as well that could
be given, which in this case are all set to zero and the defaults are used.

If the function above returns `NULL`, the service has not been created due to an error.

Once the service is created, its task is started in suspended mode.  To actually make the service run, it needs to be
resumed.  This can be done through the `skin_writer_resume()` function, if the return value from `skin_service_add()` is
kept, or more easily by resuming all tasks in the skin:

    skin_resume(skin);

### The `write()` Callback

Skinware automatically calls the `write()` callback whenever new data is required, whether periodically or upon reader
request.  At this point, the buffer inside which the callback should write the service results is already locked.

The prototype for this function should be as follows:

    int service_write(struct skin_writer *writer, void *mem, size_t size, void *user_data);

This callback is given the following information:

- The handle to the writer, most likely unused in this callback (but see the _advanced tip_ below),
- The buffer to fill with service results.  The service could be providing any kind of data, therefore this memory is
  typeless (`void *`),
- Size of the service memory.  The service should already know this,
- User defined pointer that was given to `skin_service_add()`, to avoid having to use global variables.

If this function returns a non-zero value, the writer is marked as _bad_.  Similar to [[drivers | 2-Driver-Skinware]],
this could be used to externally restart the service if necessary.

> **Advanced Tip**
>
> The service is assumed to provide complete data on each call to the `write()` callback.  If the service requires to
> update only parts of the service data, it would need to specifically copy data from the previous data buffer into the
> current buffer.  If the service ignores this step and simply writes only parts of the current buffer, the other parts
> of the buffer may contain boundlessly old data, which can be very confusing for the service user.
>
> To copy the data from the previous buffer to the current one, before writing the new service data, simply do:
>
>     skin_writer_copy_last_buffer(writer);
>
> If your writer _always_ completely overwrites the old service data on each call to `write()`, there is no need for
> the call to `skin_writer_copy_last_buffer()`, and in fact that would be inefficient. 

---

Next: Build [[a complete service provider | 4-Service-Provider-Example]].
