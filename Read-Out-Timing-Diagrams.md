The MSD detector foresees five daisy-chains of two IDE1140s, for a total of 10 FEs. One ADC samples the ouput of one daisy chain, and the GW commands the ADCs in parallel.

# IDE1140 Read-Out
The following figure shows the operations that the GW performs to readout a daisy-chain of two IDE1140s.
![Readout Operations for a daisy-chain of two IDE1140](https://github.com/PerugiaOverNetDAQ/msdintf/blob/master/doc/img/two_IDE1140_operations.png)

This is the list of the operations:
1. Wait for a trigger to occur
1. Send a _dReset_ pulse
1. Wait for the peaking-time (t<sub>pt</sub>) of the IDE1140. Usually this time is t<sub>pt</sub>=6.5 us
1. Drive low the _hold_b_ line after t<sub>pt</sub>: sample the analog values of the IDE1140 channels. This operation needs the same time as a clock period
1. Drive low the _shift_in_b_ line: activate the output multiplexer of the first IDE1140 in the daisy-chain. This operation needs the same time as a clock period
1. Send 128 (or the number of channels in a daisy-chain, n<sub>ch</sub>) clock cycles to the _clk_b_ line: for each falling-edge the IDE1140 output multiplexer will output the value of an analog channel
    - The period T of this clock depends on the ADC sampling sequence
1. Sample the 128 analog values with the external ADC: see the next section for details
1. At the 65th falling-edge of the clock, the first IDE1140 in the daisy chain drives low its _shift_out_b_ line, which is connected to the _shift_in_b_ line of the second IDE1140 of the daisy-chain. This starts the read-out of such FE
    - The first clock of each IDE1440 is long twice the period of the base clock period
1. Send a _dReset_ pulse: this could be interchanged with an additional _clk_b_ falling edge
1. Assert an artificial busy line to avoid trigger that are closer in time than a predefined time threshold. The time length of this busy is t<sub>ab</sub>

Please note that a single IDE1140 needs 65 clock cycles to complete a read-out: the 65th clock cycle is used to output the _shift_out_b_ signal. Since we connected the clock in parallel to the two IDE1140s, the 65th clock cycle of the first IDE1140 corresponds to the 1st clock cycle of the second IDE1140, eliminating the need for an additional clock cycle. This is needed, however, at the end of the read-out of the second IDE1140, to have the multiplexer of the FE to be reset.

Instead of provigind this additional clock cycle, we use the _dReset_ line to reset the digital part of the IDE1140. We send a _dReset_ pulse at the beginning of the read-out, when the FPGA receives a trigger. In such a way, we are sure that the read-out starts from the first channel even in case of possible errors. The _dReset_ pulse at the end of the readout is redundant.


# AD7276 Operations
The following figure shows the readout operations for an AD7276 ADC.
![Readout Operations for an AD7276 ADC](https://github.com/PerugiaOverNetDAQ/msdintf/blob/master/doc/img/AD7276_ro.png)

The list of operations is:
1. Drive low the _cs_b_ line: sample the incoming analog value
1. Send 16 clock cycles to the ADC: for each falling edge, the ADC outputs one bit of the 16-bit digital word, starting from the most-significant bit
    - The output word is framed by two leading zeroes and two trailing zeroes
1. Drive high the _cs_b_ line: no additional conversion shall be started before a t<sub>quiet</sub> time

The AD7276 has also an additional mode, that we call _Fast Mode_, which reduces readout time. The _cs_b_ line can be driven high at the 14th clock cycle, since the ADC needs only this time to convert the input.

In the FOOT MSD case, the FPGA GW drives low the _cs_b_ line for each of the IDE1140 channels, after the t<sub>adcDel</sub> programmable delay.


# Read-Out Time

The read-out time can be computed as
<img src="https://render.githubusercontent.com/render/math?math={t_{RO} = t_{pt} %2B (n_{ch} %2B 3) \cdot T %2B t_{ab}}#gh-light-mode-only">
<img src="https://render.githubusercontent.com/render/math?math={\color{white}t_{RO} = t_{pt} %2B (n_{ch} %2B 3) \cdot T %2B t_{ab}}#gh-dark-mode-only">

From the AD7276 interface implementation, we observe that the total time to convert and readout the ADC is 660 ns. This sets T=660 ns and the total conversion rate to 1.5 Msps.
Using t<sub>pt</sub>=6.5 us and n<sub>ch</sub>=128, we can simplify the readout time to 
<img src="https://render.githubusercontent.com/render/math?math={t_{RO} = 131.66 \mu s %2B t_{ab}}#gh-light-mode-only">
<img src="https://render.githubusercontent.com/render/math?math={\color{white}t_{RO} = 92.96 \mu s %2B t_{ab}}#gh-dark-mode-only">

t<sub>RO</sub> for typical t<sub>ab</sub> values are
| t<sub>ab</sub> (us) | t<sub>RO</sub> (us) | f<sub>trig MAX</sub> (kHz) |
|----------------|----------------|----------------------|
| 0              | 92.96          | 10.7                 |
| 40             | 132.96         | 7.5                  |
|100             | 192.96         | 5.2                  |

In some real-case scenarios, we experienced read-out crashes for t<sub>ab</sub>=0 us. A reasonable value would be t<sub>ab</sub>=40 us, that can be trimmed in case a higher trigger frequency is needed.

Please note that t<sub>adcDel</sub> does not affect the read-out time either because it is too small (in case t<sub>ab</sub>=0 us) or it is included in t<sub>ab</sub> (in case t<sub>ab</sub>>0 us). Also the transfer time from FPGA to HPS is not considered, which is in the order of 2.5 us given the current architecture of the GW.

---

If, in future, we move to 3 Msps (or T=330 ns) readout, we would obtain the following t<sub>RO</sub>
| t<sub>ab</sub> (us) | t<sub>RO</sub> (us) | f<sub>trig MAX</sub> (kHz) |
|----------------|----------------|----------------------|
| 0              | 49.73          | 20.1                 |
| 40             | 89.73          | 11.1                 |
|100             | 149.73         | 6.6                  |

