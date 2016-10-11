Table of Contents
=================

  * [Introduction](#introduction)
  * [API](#api)
  * [SputnikMessage](#sputnikmessage)
  * [Events](#events)


# Introduction
The Sputnik engine provides support for self-organizing client/server mesh via UDP broadcasting.
The Sputnik-module is initialized by calling the constructor.

Calling the constructor will not, however, start sending or listening  anything. Call to appropriate API method is required for that.

#API

<pre><code>Sputnik(const std::string & theConfig); </code></pre>
theConfig must specify the config++ configuration file name

<pre><code>void Launch(bool backend_mode); </code></pre>
If backend_mode is true, start actively listen to broadcasts.
Otherwise if backend_mode is false, initialize communication and send/receive SDR (Service Discovery Request) messages.

Will start a separate boost::thread for this functionality, so call the Launch() method returns almost immediately.

<pre><code> int Broadcast(const std::string & theMessageBuffer); </code></pre>

Send a pre-formatted broadcast packet to all the  servers in the network.

#SputnikMessage

SputkikMessage is a data packet delivered via UDP broadcast to all the servers (both frontend and backend) in the Smartmet server message.

The message processing is implemented via <a href="https://developers.google.com/protocol-buffers/">Google Protocol Buffers</a>. The current schema for UDP Messages is:

<pre><code>package BrainStorm; </code></pre>

<pre><code>
message SputnikMessage
{
// Human-readable name of the sending host (REQUIRED)
required string name = 1;
</code></pre>

<pre><code> 
// This specified the type of the SputnikMessage (REQUIRED)
enum MessageTypes
{
SERVICE_DISCOVERY_REQUEST = 0;
SERVICE_DISCOVERY_REPLY = 1;
SERVICE_DISCOVERY_BEACON = 2;
}
required MessageTypes messageType = 2;
</code></pre>

<pre><code>
// This specified the SputnikMessage sequence number, so that messages
// target to correct machine in case of multiple broadcasts.
required int32 seqnum = 3;
 </code></pre>

<pre><code>
// hostInfo submessage used for server discovery
message HostInfo {
required string ip = 1; // IP address of the backends HTTP server
required int32 port = 2; // IP port of the backends HTTP server
required string comment = 3; // Comment associated with this host
required float load = 4; // Current load of this server
}
optional HostInfo host = 4;
</code></pre>

<pre><code> 
// Service submessage used for service discovery
message Service
{
required string uri = 1; // URI of the service
required int32 lastupdate = 2;// Unix timestamp for the last data update
required bool allowcache = 4; // Whether caching of this service is allowed
</code></pre>

<pre><code> 
}
repeated Service services = 8;
</code></pre>

<pre><code> } </code></pre>

# Events
The UDP Broadcast must be done by the backend in the following events:

1. Data update in Service, i.e., plugin has uploaded some data and caches should be flushed.
2. Backend server Service additions, i.e. new plugin loaded.
3. Backend server Service removal, i.e. plugin unloaded.
4. Backend server start
5. Backend server shutdown

The UDP Broadcast must be done by the frontend in the following events:

1. Frontend server start
2. Periodically to refresh Service and routing information
3. Data update?? (which, what and where? needs concrete specifications...)

These UDP broadcasts are mostly done  automatically  by Sputnik using the related Services-information.

Some broadcasts must specifically initiated by an engine/plugin in  situations where data refresh is needed are not known to  Sputnik.
