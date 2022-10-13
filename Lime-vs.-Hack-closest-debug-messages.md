"""text
code();

(sdr_project_env) treacyth@tcdastro-Latitude-7290:~/SDR_data_files/Week5$ soapy_power -r 20M -f 80M:100M -B 10k -O hack_wed_buffer.txt -n 6000 -R -D none --fft-window boxcar --debug -s 8160
DEBUG: pyfftw module found (using 8 threads by default)
[INFO] Opening HackRF One #0 f77c60dc27746ec3...
INFO: Using device: HackRF One
DEBUG: SoapySDR stream - args: {}
DEBUG: SoapySDR stream - buffer size: 8160
DEBUG: SoapySDR stream - read timeout: 0.100408
INFO: repeats: 6000
INFO: samples: 12000000 (time: 0.60000 s)
INFO: max_buffer_size (samples): 13113120 (repeats: 6556.56, time: 0.65566 s)
INFO: buffer_size (samples): 12003360 (repeats: 6001.68, time: 0.60017 s)
INFO: buffer_repeats: 1
INFO: overlap: 0.00000
INFO: bin_size: 10000.00 Hz
INFO: bins: 2000
INFO: bins (after crop): 2000
INFO: sample_rate: 20.000 MHz
INFO: sample_rate (after crop): 20.000 MHz
INFO: freq_range: 20.000 MHz
INFO: hopping: YES
INFO: hop_size: 20.000 MHz
INFO: hops: 1
INFO: min_center_freq: 90.000 MHz
INFO: max_center_freq: 90.000 MHz
INFO: min_freq (after crop): 80.000 MHz
INFO: max_freq (after crop): 100.000 MHz
DEBUG: Frequency hops table:
DEBUG:   Min:          Center:       Max:    
DEBUG:     80.000 MHz    90.000 MHz   100.000 MHz
DEBUG: Run: 1
DEBUG:   Frequency hop: 90000000.00 Hz
DEBUG:     Tune time: 0.001 s
DEBUG:     Repeat: 1
DEBUG:       Acquisition time: 0.586 s
DEBUG:     Total hop time: 0.630 s
DEBUG:   Total run time: 0.631 s
DEBUG: FFT time: 0.225 s
DEBUG: Number of USB buffer overflow errors: 0
DEBUG: PSD worker threads: 8
DEBUG: Max. PSD queue size: 0 / 80
DEBUG: Writer worker threads: 1
DEBUG: Max. Writer queue size: 1 / 100
INFO: Total time: 1.168 s
(sdr_project_env) treacyth@tcdastro-Latitude-7290:~/SDR_data_files/Week5$ soapy_power -r 20M -f 80M:100M -B 10k -O lime_wed_buffer.txt -n 6000 -R -D none --fft-window boxcar --debug -s 8160
DEBUG: pyfftw module found (using 8 threads by default)
[INFO] Make connection: 'LimeSDR Mini [USB 3.0] 1D7514CAC3A438'
[INFO] Reference clock 40.00 MHz
[INFO] Device name: LimeSDR-Mini
[INFO] Reference: 40 MHz
[INFO] LMS7002M register cache: Disabled
[INFO] RX LPF configured
INFO: Using device: LimeSDR-Mini
DEBUG: SoapySDR stream - args: {}
[INFO] Rx calibration finished
DEBUG: SoapySDR stream - buffer size: 8160
DEBUG: SoapySDR stream - read timeout: 0.100408
INFO: repeats: 6000
INFO: samples: 12000000 (time: 0.60000 s)
INFO: max_buffer_size (samples): 13113120 (repeats: 6556.56, time: 0.65566 s)
INFO: buffer_size (samples): 12003360 (repeats: 6001.68, time: 0.60017 s)
INFO: buffer_repeats: 1
INFO: overlap: 0.00000
INFO: bin_size: 10000.00 Hz
INFO: bins: 2000
INFO: bins (after crop): 2000
INFO: sample_rate: 20.000 MHz
INFO: sample_rate (after crop): 20.000 MHz
INFO: freq_range: 20.000 MHz
INFO: hopping: YES
INFO: hop_size: 20.000 MHz
INFO: hops: 1
INFO: min_center_freq: 90.000 MHz
INFO: max_center_freq: 90.000 MHz
INFO: min_freq (after crop): 80.000 MHz
INFO: max_freq (after crop): 100.000 MHz
DEBUG: Frequency hops table:
DEBUG:   Min:          Center:       Max:    
DEBUG:     80.000 MHz    90.000 MHz   100.000 MHz
DEBUG: Run: 1
DEBUG:   Frequency hop: 90000000.00 Hz
[INFO] Selected RX path: LNAW
DEBUG:     Tune time: 0.060 s
DEBUG:     Repeat: 1
DEBUG:       Acquisition time: 0.468 s
DEBUG:     Total hop time: 0.560 s
DEBUG:   Total run time: 0.561 s
DEBUG: FFT time: 0.233 s
DEBUG: Number of USB buffer overflow errors: 0
DEBUG: PSD worker threads: 8
DEBUG: Max. PSD queue size: 0 / 80
DEBUG: Writer worker threads: 1
DEBUG: Max. Writer queue size: 1 / 100
INFO: Total time: 1.104 s

"""