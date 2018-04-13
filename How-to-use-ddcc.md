# How to use ddcc

*ddcc* requires the user to compile a few basic pieces of information to measure differential travel-times:
1. Waveform data
2. Event data
3. Phase data
4. Configuration

Waveform data are stored in an *ASDF* file (an extension of *HDF5*), event and phase data are stored in a *pandas.HDFStore* file (another extension of *HDF5*), and configuration parameters are stored in a Python configuration file.

## Waveform data
Please refer to [pyasdf documentation](https://seismicdata.github.io/pyasdf/) for details on how to actually build the ASDF waveform file. 

Waveform data should be pre-processed (filtered and resampled if necessary) and tagged with a tag format "event$EVENTID" where $EVENTID is the unique identifier described in the **Event and phase data** section. The program will use this tag to look up waveforms to correlate.

Code to build the ASDF file might look something like this
```python
>>> import pyasdf
>>> with pyasdf.ASDFDataSet("wfs.asdf") as asdf:
...     for evid in range(2008000001, 2008000011):
...         for wffile in get_wffiles(evid):
...             pyasdf.add_waveforms(wffile,
...                                  tag="event%d" % evid)
```

## Event and phase data
To create the file for event and phase data, create DataFrames as described below, and save them to an *HDFStore* like this
```python
>>> import pandas as pd
>>> df_event = create_event_DataFrame()
>>> df_phase = create_phase_DataFrame()
>>> with pd.HDFStore("events.h5", "a") as store:
...     store["event"] = df_event
...     store["phase"] = df_phase 
```
Make sure you save them under the "event" and "phase" keys, so the program can find the data.

### Event data
Event data are the earthquake locations and five pieces of information are needed for each event: 
1. **evid**
    - unique integer identifying the event
2. **lat**
    - latitude of the event
3. **lon**
    - longitude of the event
4. **depth**
    - depth of the event
5. **time**
    - origin time of the event as a UNIX/epoch timestamp (seconds since 1 January 1970)

The event IDs need to be set as the DataFrame index, and they will be used to link phase and waveform data to events, so they need to be consistent across the **event** DataFrame, the **phase** DataFrame, and the waveform tags in the waveform file.

#### Example event DataFrame
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>lat</th>
      <th>lon</th>
      <th>depth</th>
      <th>time</th>
    </tr>
    <tr>
      <th>evid</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2008000001</th>
      <td>33.6020</td>
      <td>-116.6225</td>
      <td>12.4896</td>
      <td>1.199146e+09</td>
    </tr>
    <tr>
      <th>2008000002</th>
      <td>33.6014</td>
      <td>-116.7256</td>
      <td>14.3430</td>
      <td>1.199155e+09</td>
    </tr>
    <tr>
      <th>2008000003</th>
      <td>33.5152</td>
      <td>-116.5115</td>
      <td>12.8316</td>
      <td>1.199157e+09</td>
    </tr>
    <tr>
      <th>2008000004</th>
      <td>33.6074</td>
      <td>-116.7379</td>
      <td>28.9030</td>
      <td>1.199165e+09</td>
    </tr>
    <tr>
      <th>2008000005</th>
      <td>33.6238</td>
      <td>-116.6602</td>
      <td>14.8372</td>
      <td>1.199166e+09</td>
    </tr>
    <tr>
      <th>2008000006</th>
      <td>33.9388</td>
      <td>-117.2872</td>
      <td>22.7629</td>
      <td>1.199170e+09</td>
    </tr>
    <tr>
      <th>2008000007</th>
      <td>33.9024</td>
      <td>-117.0262</td>
      <td>21.9397</td>
      <td>1.199171e+09</td>
    </tr>
    <tr>
      <th>2008000008</th>
      <td>33.7005</td>
      <td>-116.7329</td>
      <td>21.5877</td>
      <td>1.199171e+09</td>
    </tr>
    <tr>
      <th>2008000009</th>
      <td>33.6223</td>
      <td>-116.6621</td>
      <td>14.2117</td>
      <td>1.199171e+09</td>
    </tr>
    <tr>
      <th>2008000010</th>
      <td>33.6120</td>
      <td>-116.7106</td>
      <td>29.9886</td>
      <td>1.199171e+09</td>
    </tr>
  </tbody>
</table>

### Phase data
Phase data describe the registered arrivals and six pieces of information are needed for each phase: 
1. **evid** - must be DataFrame index
    - unique integer identifying the event that the phase is associated with
2. **net**
    - network the recording station belongs to
3. **sta**
    - station the arrival was recorded on
4. **chan**
    - channel the arrival was recorded on
5. **phase**
    - type of phase, eg. "P" or "S"
6. **time**
    - arrival time as a UNIX/epoch timestamp (seconds since 1 January 1970)

#### Example phase DataFrame
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>net</th>
      <th>sta</th>
      <th>chan</th>
      <th>phase</th>
      <th>time</th>
    </tr>
    <tr>
      <th>evid</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2008000001</th>
      <td>PB</td>
      <td>B082</td>
      <td>EHZ</td>
      <td>P</td>
      <td>1.199146e+09</td>
    </tr>
    <tr>
      <th>2008000001</th>
      <td>PB</td>
      <td>B082</td>
      <td>EH1</td>
      <td>S</td>
      <td>1.199146e+09</td>
    </tr>
    <tr>
      <th>2008000001</th>
      <td>PB</td>
      <td>B086</td>
      <td>EHZ</td>
      <td>P</td>
      <td>1.199146e+09</td>
    </tr>
    <tr>
      <th>2008000001</th>
      <td>PB</td>
      <td>B086</td>
      <td>EH1</td>
      <td>S</td>
      <td>1.199146e+09</td>
    </tr>
    <tr>
      <th>2008000001</th>
      <td>PB</td>
      <td>B087</td>
      <td>EHZ</td>
      <td>P</td>
      <td>1.199146e+09</td>
    </tr>
    <tr>
      <th>2008000001</th>
      <td>PB</td>
      <td>B087</td>
      <td>EH2</td>
      <td>S</td>
      <td>1.199146e+09</td>
    </tr>
    <tr>
      <th>2008000001</th>
      <td>PB</td>
      <td>B081</td>
      <td>EHZ</td>
      <td>P</td>
      <td>1.199146e+09</td>
    </tr>
    <tr>
      <th>2008000001</th>
      <td>PB</td>
      <td>B081</td>
      <td>EH2</td>
      <td>S</td>
      <td>1.199146e+09</td>
    </tr>
    <tr>
      <th>2008000001</th>
      <td>CI</td>
      <td>PMD</td>
      <td>HHZ</td>
      <td>P</td>
      <td>1.199146e+09</td>
    </tr>
    <tr>
      <th>2008000001</th>
      <td>CI</td>
      <td>PMD</td>
      <td>HHE</td>
      <td>S</td>
      <td>1.199146e+09</td>
    </tr>
  </tbody>
</table>

## Configure ddcc
Configuring ddcc is straight forward, just edit the default configuration file.