# Pykurento

## Yo, Listen Up - I Got Something to Say

I'm no longer actively developing this project, it's true  
Sorry to those who were interested, but I'm passing the mic to you  
Feel free to fork it, take it, make it your own  
'Cause I'm moving on, leaving this code zone  

## What Is This Ill Creation?

So check it - I built this [Kurento](http://www.kurento.org/docs/5.0.3/what_is_kurento.html) client in Python, that's right  
Using [websocket-client](https://github.com/liris/websocket-client) for my transport layer so tight  
I call it Pykurento and I'm mighty proud  
Of this code I'm dropping on the crowd  

## Installing My Sounds

Yo, if you want to get down with my creation  
Just run this command, no hesitation:

```
pip install git+https://github.com/minervaproject/pykurento.git#egg=pykurento
```

## How I Use It

Let me show you how I rock a loopback pipeline  
In a tornado request handler - it's so fine  
Check out my example, it's simple and clean  
The illest code you've ever seen:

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

[Peep my loopback.html source](https://github.com/minervaproject/pykurento/blob/master/examples/views/loopback.html)

## How I Develop This Joint

### Getting My Source and Dependencies

Yo, here's how I grab the source code, word  
These are the commands - haven't you heard?

```
git clone https://github.com/minervaproject/pykurento
cd ./pykurento
pip install -r examples/requirements.txt
```

### Running My Examples (That's How I Roll)

When I want to run my examples, I just type:

```
./examples/app.py
```

Or if I'm feeling different, switching up my game:

```
PORT=8080 ./examples/app.py
```

Now listen up, 'cause here's the deal  
My examples assume KMS is localhost:8888, that's for real  
The easiest way I make this work during my development session  
Is setting up an SSH tunnel - that's my progression:

```
ssh -nNT -i <identity file> -L 8888:localhost:8888 <user>@<server address>
```

## My License (Keepin' It Legal)

Just like Kurento, I'm releasing this under [LGPL version 2.1](http://www.gnu.org/licenses/lgpl-2.1.html)  
'Cause I believe in free software, and sharing's how it's done  

---

*No sleep till Brooklyn! No sleep till... my code compiles!*

