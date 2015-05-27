## All About Services

Services are the core of what Skinware does and how it works.  Essentially, a service is a sort of IPC (inter-process
communication) where one thread (the _writer_) provides periodic data to another thread (the _reader_) using multiple
buffers and reader-writer locks.  In the [[the user applications tutorial | Applications]], it was mentioned that
readers could be periodic, sporadic or soft real-time.  The writers themselves could either be periodic or sporadic.

> **Advanced Tip**

> In [[the drivers tutorial | Drivers]], the writers were mentioned to be periodic. Those writers could also have been
> sporadic, although for a driver that is likely not useful.

An application that provides data through a writer is a service provider and an application that retrieves these data
using a reader is a service user.  The applications are not restricted to a single role though, so for example an
application could be user of a couple of services, user of the skin sensor data, and provider of a couple other
services.

### Writers

Writers are either periodic or sporadic.  A periodic writer fills in the communication buffers with new data
periodically, even if there are no users.  A sporadic writer on the other hand awaits a request from at least one reader
before proceeding with providing data.  If there are further requests from other readers while the writer is working, it
is intelligent enough to notify all of those readers that there is new data available and their request is already
serviced.

Periodic writers are useful for data processing that closely follows the sensor data itself, so as the data is
periodically acquired, so is the service periodically provided.  On the other hand, a service that is rarely required or
has unboundedly long execution time would better be sporadic.

### Readers

The readers are either periodic, sporadic or soft real-time.  Soft real-time readers are not periodic, and they depend
on the reader-writer locks used for communicating with the writer to be awaken whenever there is new data.  This is
useful for soft real-time applications.

The following table briefly shows how the various writer and reader modes cooperate.  There are slight variations when
the communication uses a single buffer, but by all means, multi-buffer communication is recommended.

<table>
<thead><tr><th></th><th>Periodic Reader</th><th>Sporadic Reader</th><th>Soft Reader</th></tr></thead>
<tbody><tr><th>Periodic Writer</th><td><pre>


If no New Buffer
  Wait for New Buffer

Acquire Data

Wait Period

Loop
</pre></td><td><pre>
Wait for User Request

If no New Buffer
  Wait for New Buffer

Acquire Data


Respond to User
Loop
</pre></td><td><pre>


If no New Buffer
  Wait for New Buffer

Acquire Data



Loop
</pre></td></tr></tbody>
<tbody><tr><th>Sporadic Writer</th><td><pre>


Request Writer for Data
Await Response from Writer

Acquire Data

Wait Period

Loop
</pre></td><td><pre>
Wait for User Request

Request Writer for Data
Await Response from Writer

Acquire Data


Respond to User
Loop
</pre></td><td><pre>


Request Writer for Data
Await Response from Writer

Acquire Data



Loop
</pre></td></tr></tbody>
</table>

> **Advanced Tip**
>
> The combination of sporadic writer and soft real-time reader could be deadly as the reader continuously sends requests
> to the writer, which immediately starts providing data.  After the writer is done, the reader is awakened, which then
> proceeds with reading the data and sending another request.  This is effectively busy-looping.  Furthermore, multiple
> readers would suffer race conditions, but the details are beyond this explanation. To prevent busy-looping, the soft
> readers are forced to have a small delay after each read.  This also largely prevents the race condition from
> happening, but doesn't guarantee it won't happen either.  The race condition could result in increased acquisition
> delay for certain tasks, but is deemed acceptable as those readers are not hard real-time anyway.
>
> All this said, know that sporadic writers and soft real-time readers are not a very good combination.

---

Next: See [[service provider's interaction with Skinware | 2-Service-Provider-Skinware]] or
[[service user's interaction with Skinware | 3-Service-User-Skinware]] to see how to provide data through writers and
retrieve service data through readers respectively.
