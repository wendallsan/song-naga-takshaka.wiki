## How use Lookup Tables  

### Test Case:  
You've got a knob.  It produces a float with a range of [0.0...1.0].  
You've got points for a curve, these points are stored in an  enum.  
You can use a lookup to find the nearest point on that curve that corresponds to the knob position.  From there, you can use linear interpolation to figure out the corresponding point along the line segment between this point and the next point on the curve to get a more precise result than just using the values stored in the curve.

```
#include "daisy_seed.h"
#include "daisysp.h"
#define CURVE_POINTS 17
#define DETUNE_CURVE { 0.0, 0.00967268, 0.0220363, 0.0339636, 0.0467636, 0.0591273, 0.0714909, 0.0838545, 0.0967273, 0.121527, 0.147127, 0.193455, 0.243418, 0.2933815, 0.343345, 0.3928, 1.0 }
using namespace daisy;
DaisySeed hw;
float knobValue,
    lookupResult,
	detuneLookupTable[ CURVE_POINTS ] = DETUNE_CURVE;
int knobCurveIndex;
enum AdcChannel { waveformKnob, NUM_ADC_CHANNELS };
float lookup( float knobAmount ){
    // GET THE MIN POSSIBLE AMOUNT ON THE LOOKUP TABLE, WHICH IS THE VALUE AT THE CURVE INDEX
	float minLookupValue = detuneLookupTable[ knobCurveIndex ];
    // GET THE MAX POSSIBLE AMOUNT ON THE LOOKUP TABLE, WHICH IS THE NEXT VALUE ON THE CURVE
	float maxLookupValue = detuneLookupTable[ knobCurveIndex + 1 ];
    // GET THE MIN POSSIBLE AMOUNT OF THE KNOB VALUE, WHICH IS THE INDEX DIVIDED BY THE NUMBER OF CURVE POINTS
	float minKnobPosition = ( float )knobCurveIndex / CURVE_POINTS;
	// GET THE MAX POSSIBLE AMOUNT OF THE KNOB VALUE, WHICH IS THE INDEX DIVIDED BY THE NUMBER OF CURVE POINTS
    float maxKnobPosition = ( ( float )knobCurveIndex + 1 ) / CURVE_POINTS;
    // FIGURE OUT HOW FAR BETWEEN THE MIN AND MAX POINTS ON THE KNOB THAT THE CURRENT VALUE IS
    // FIGURE OUT THE VALUE ON THE LOOKUP TABLE THAT CORRESPONDS WITH THIS SAME POINT
    // RETURN THAT VALUE ON THE LOOKUP TABLE
	return minLookupValue + ( ( maxLookupValue - minLookupValue ) * ( ( knobAmount - minKnobPosition ) / ( maxKnobPosition / minKnobPosition ) ) );
}
int main(){
	hw.Init();
	AdcChannelConfig adcConfig[ NUM_ADC_CHANNELS ];
    adcConfig[ waveformKnob ].InitSingle( daisy::seed::A0 );
	hw.adc.Init( adcConfig, NUM_ADC_CHANNELS );
    hw.adc.Start();
	while( true ){
		knobValue = hw.adc.GetFloat( waveformKnob );
		knobCurveIndex = knobValue * CURVE_POINTS;
        lookupResult = lookup( knobValue );
		System::Delay( 1 );
	}
}
```
## Menu Diving!  

Takshaka has a "Mode" switch which, when enabled, puts the synthesizer into an alternate mode of operation, allowing access to secondary controls.  These are:  

- Suboscillator waveform - adjust Rumble knob
- Filter type - adjust Howl knob
- Filter Poles - adjust the res knob
- Drive distortion type - adjust the drive knob
- Amp Envelope - adjust the A S and D+R knobs
- LFO Waveform Select - adjust the Slither knob
- DSP Effect type - adjust the "T" knob  

## Let's build a Filter!  

My vision for the Takashaka Filter is to provide a filter that operates in several modes and with 1 to 4 poles.  I haven't found a class in the DaisySP library that will do this, although the Svf class provides a two-pole filter that outputs several modes.  So I'm going to try to develop a filter that will meet my needs!  

A basic digital filter:  
```
A = A - K * A + I  
^ A = accumulator content  
        ^ K = leakage constant
                ^ I = input sample  
```  
This statement is executed for each input sample and successive values of A are the output samples.  
