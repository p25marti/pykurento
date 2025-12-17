# Pykurento

## Yo, Real Talk - Project Status

Listen up, I gotta keep it real with y'all - we ain't actively developing this project no more. I know that's a bummer for those who were vibing with it, but check it - feel free to fork this joint and make it your own. That's the beauty of open source, know what I'm saying?

## What's the 411?

Yo, let me break it down for you - Pykurento is my ill [Kurento](http://www.kurento.org/docs/5.0.3/what_is_kurento.html) client that I crafted in Python. For those who don't know, I'm rocking the [websocket-client](https://github.com/liris/websocket-client) library for the transport layer - that's how we keep the connection fresh and the data flowing like rhymes at a cipher.

## Installing This Dope Tool

Check it, getting this bad boy installed is mad simple. Just run this command and you're golden:

```
pip install git+https://github.com/minervaproject/pykurento.git#egg=pykurento
```

## Usage - How I Roll

Aight, let me show you how to kick it with this library. Here's a def example of a loopback pipeline I created in a tornado request handler. Watch how smooth this flows:

```python
from pykurento import KurentoClient, media

kurento = KurentoClient("ws://localhost:8888/kurento")

class LoopbackHandler(tornado.web.RequestHandler):
  def get(self):
    with open("loopback.html","r") as f:
      self.finish(f.read())

  def post(self):
    sdp_offer = self.request.body
    pipeline = kurento.create_pipeline()
    wrtc_pub = media.WebRtcEndpoint()
    sdp_answer = wrtc_pub.process_offer(sdp_offer)
    wrtc_pub.connect(wrtc_pub)
    self.finish(str(sdp_answer))
```

[Source for loopback.html](https://github.com/minervaproject/pykurento/blob/master/examples/views/loopback.html)

## Developing - For My Fellow Code Warriors

### Grabbing the Source and Dependencies

Yo, if you wanna get down with the development flow, here's what you gotta do:

```
git clone https://github.com/minervaproject/pykurento
cd ./pykurento
pip install -r examples/requirements.txt
```

### Running the Examples - Let's Get This Party Started

Fire up the examples with this simple command:

```
./examples/app.py
```

Or if you wanna switch up the port (because that's how you do):

```
PORT=8080 ./examples/app.py
```

Now peep this - the examples assume your KMS address is chillin' at localhost:8888. The slickest way to make this work during development is to set up an SSH tunnel to your media server. Check the technique:

```
ssh -nNT -i <identity file> -L 8888:localhost:8888 <user>@<server address>
```

## License - The Legal Joint

Just like Kurento keeps it official, I'm releasing this client under the terms of the [LGPL version 2.1](http://www.gnu.org/licenses/lgpl-2.1.html) license. That's how we do it in the open source game, keeping it free and legal for the whole crew.

