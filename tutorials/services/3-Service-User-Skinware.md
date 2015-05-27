## Service Providers in Skinware

In the [[previous page in this tutorial | 1-All-About-Services]], reader threads were introduced, which are the means
for acquiring data from Skinware.  In this page, some of the relevant parts of the API are shown.  This is not an
exhaustive list of available API.

### Starting up Skinware

Before using Skinware, it needs to be set up using `skin_init()` and in the end, cleaned up using `skin_free()`.
Please see details in [[this small page | Startup]].

### Attaching to a Service in Skinware

Attaching to a Skinware service is done through the `skin_service_attach()` function.  There are two pieces of
information that are absolutely necessary when attaching to a service.  One is the name of the service, without which
you cannot identify the service you want to attach it, and the other is the format of the service data, without which
you cannot interpret the service data.

One way to convey the information regarding the format of the data is for the service provider to also provide a header
file which declares the data type of the service memory.  The service provider could also choose to hide this type and
instead provide a library to the service user that can extract information from the service data.  The
[[spatial calibration service | Calibrator]] in fact uses the later method.

Here is the function prototype and a sample usage of `skin_service_attach()`:


    struct skin_reader *skin_service_attach(struct skin *skin,
                                            const struct skin_reader_attr *attr,
                                            const urt_task_attr *task_attr,
                                            const struct skin_reader_callbacks *callbacks);


    skin_service_attach(skin,
                        &(struct skin_reader_attr){
                            .name = "SRV",
                         },
                        &(urt_task_attr){
                            .period = 1000000000 / acquisition_rate,
                            .soft = soft_reader,
                         },
                        &(struct skin_reader_callbacks){
                            .read = service_read,
                            .user_data = data,
                         });

> **Advanced Tip**
>
> The prototype of `skin_service_attach` is in fact the following:
>
>     struct skin_reader *skin_service_attach(struct skin *skin,
>                                             const struct skin_reader_attr *attr,
>                                             const urt_task_attr *task_attr,
>                                             const struct skin_reader_callbacks *callbacks,
>                                             int *error, ...);
>
> With a bit of macro magic, the last parameter (`error`) is made optional and defaults to `NULL`.  If provided, it will
> return the reason why the function has failed, it if fails.  The same mechanism is used with `skin_init()`.

In the above example, the following information is provided to Skinware to attach to the service:

- The name of the service,
- The period in which data should be read.  If the period is 0, the reader is created in sporadic mode.  If the reader
  is marked as soft, the period is ignored and the reader is created in soft mode,
- Callback that reads the data.  A user defined pointer is taken as well to be given to the callback to
  avoid having to use global variables.

The call to `skin_service_attach()` could contain other parameters as well, which in this case are all set to zero and
the defaults are used.

If the function above returns `NULL`, the service has not been attached to due to an error.

Once the service is attached to, its reader task is started in suspended mode.  To actually make the reader run, it
needs to be resumed.  This can be done through the `skin_reader_resume()` function, if the return value from
`skin_service_attached()` is kept, or more easily by resuming all tasks in the skin:

    skin_resume(skin);

### The `read()` Callback

Skinware automatically calls the `read()` callback whenever new data can be acquired, whether periodically, upon
application request or as soon as it can.  At this point, the buffer from which the callback should read the service
results from is already locked.  For the sake of allowing the writer thread to swap buffers in the presence of multiple
readers that each may have a buffer locked, it is generally a good idea to keep the read callback short.  If long
processing based on service data is required, it is advised to take a copy of the service data and process them outside
this callback.

The prototype for this function should be as follows:

    void service_read(struct skin_reader *reader, void *mem, size_t size, void *user_data);

This callback is given the following information:

- The handle to the reader, most likely unused in this callback,
- The buffer from which service results should be read from.  The service could be providing any kind of data, therefore
  this memory is typeless (`void *`),
- Size of the service memory,
- User defined pointer that was given to `skin_service_attach()`, to avoid having to use global variables.

---

Next: Build [[a complete service user | 5-Service-User-Example]].
