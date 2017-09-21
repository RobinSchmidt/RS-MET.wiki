robin, please edit this page, I'd like to follow a standard and stick to it.

Standard functions:

for generators and effects
- setSampleRate(double v)
- bool isIdle()
- double getSample()
- void Reset()

members:
- sampleRate
- phase_inc // phase increment value
- phase // current phase

for envelopes:
- void triggerAttack()
- void triggerRelease()

Can you tell me what I should be using or what you prefer? You should make a wiki page so we can always see it and

edit by Robin:
hmm...can't i comment it or do i have to edit? the stuff above is mostly to what i adhere to in rosic and rapt (except for the idle - what is it supposed to be good for, also i'd not capitalize the Reset()). as for members: i wouldn't recommend to have sampleRate, phase_inc, phase as per the standard - some effects may not need these. a filter doesn't have a phase_inc, a waveshaper doesn't even have a sampleRate. in fact, it doesn't even need a reset. i prefer lowerCamelCase over underscore separators for member variables/functions - more economic in terms of character-count and just as readable, imho. UpperCamelCase for class names. soo, yes, it's good to have some standards and adhere to them where it makes sense, but it shouldn't be enforced for classes that don't need certain features. ...unless you need runtime polymorphism - then you could have empty default implementation for things like reset, setSampleRate, etc. - but that's not recommendable for low-level dsp classes anyway for performance reasons