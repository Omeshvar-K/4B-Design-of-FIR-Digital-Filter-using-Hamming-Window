# FIR-FILTER-DESIGN
# EXP 4 b: Design-of-FIR-Digital-Filter-using-Hamming-Window

# AIM 1:  To perform Design-of-LOWPASS FIR-Digital-Filter-using-Hamming-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
    clc ; 
    close ; 
    M=input('Enter the Odd Filter Length ='); 
    Wc=input('Enter the Digital Cut off frequency ='); 
    alpha= (M -1)/2 // Center Value 
    for n = 1:M 
    if (n ==alpha+1) 
    hd(n) = Wc/ %pi ; 
    else 
    hd(n) = sin(Wc *((n -1)-alpha)) /(((n -1)-alpha)*%pi); 
    end 
    end 
    // Hamming Window 
    for n = 1:M 
    W(n) = 0.54-(0.46*cos((2*%pi*(n-1))/(M-1))); 
    end 
    //Windowing filter coefficients 
    h = hd.*W; 
    disp(h,'Filter Coefficients are') 
    [hzm,fr]= frmag (h,256) ; 
    subplot(2 ,1 ,1) 
    plot(2*fr, hzm) 
    xlabel( ' Normalized Digital Frequency w'); 
    ylabel( 'Magnitude '); 
    title( ' Frequency Response of FIR LPF using Hamming Window ') 
    hzm_dB = 20* log10 (hzm); 
    subplot (2 ,1 ,2); 
    plot(2*fr , hzm_dB); 
    xlabel( ' Normalized Digital Frequency W' ); 
    ylabel( 'Magnitude in dB'); 
    title('Frequency Response of FIR LPF using Hamming Window');


# OUTPUT: 
<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/c00add8f-9c91-48c6-9495-bf09a4ef446f" />



# RESULT: 

Thus design of low pass FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.

# AIM 2: To perform DESIGN OF HIGH PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

    clear;
    close;
    
    N = 21;               
    wc = %pi / 2;         
    alpha = (N - 1) / 2;  
    
    hd = zeros(1, N);
    for n = 0 : N-1
        if n == alpha then
            hd(n+1) = 1 - (wc / %pi);
        else
            hd(n+1) = -sin(wc * (n - alpha)) / (%pi * (n - alpha));
        end
    end
    
    w = zeros(1, N);
    for n = 0 : N-1
        w(n+1) = 0.54 - 0.46 * cos((2 * %pi * n) / (N - 1));
    end
    
    h = hd .* w;         
    
    [H, w_freq] = frmag(h, 256); 
    
    figure;
    subplot(2, 1, 1);
    plot2d3(0:N-1, h);          
    plot(0:N-1, h, 'ro');       
    xtitle('Impulse Response', 'n', 'h(n)');
    xgrid(1);
    
    subplot(2, 1, 2);
    H_dB = 20 * log10(H);       
    plot(w_freq, H_dB);
    xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
    xgrid(1);


# OUTPUT: 

<img width="1917" height="897" alt="image" src="https://github.com/user-attachments/assets/f2aa926a-64e1-4ad3-a4b2-c567c77468fe" />



# RESULT: 
Thus design of HIGH pass FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.

# AIM 3: To perform DESIGN OF BAND PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM:     clc;
    clear;
    close;
    
    N = 21;               
    wc1 = %pi / 4;        
    wc2 = 3 * %pi / 4;    
    alpha = (N - 1) / 2;  
    
    hd = zeros(1, N);
    for n = 0 : N-1
        if n == alpha then
            hd(n+1) = (wc2 - wc1) / %pi;
        else
            hd(n+1) = (sin(wc2 * (n - alpha)) - sin(wc1 * (n - alpha))) / (%pi * (n - alpha));
        end
    end
    
    w = zeros(1, N);
    for n = 0 : N-1
        w(n+1) = 0.54 - 0.46 * cos((2 * %pi * n) / (N - 1));
    end
    
    h = hd .* w;         
    
    [H, w_freq] = frmag(h, 256); 
    
    figure;
    subplot(2, 1, 1);
    plot2d3(0:N-1, h);          
    plot(0:N-1, h, 'ro');       
    xtitle('Impulse Response', 'n', 'h(n)');
    xgrid(1);
    
    subplot(2, 1, 2);
    H_dB = 20 * log10(H);       
    plot(w_freq, H_dB);
    xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
    xgrid(1);


# OUTPUT: 

<img width="1917" height="893" alt="image" src="https://github.com/user-attachments/assets/22a23f81-a420-4b51-af85-87502ef729d8" />



# RESULT: 
Thus design of BAND pass FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.

# AIM 4: To perform DESIGN OF BAND STOP FIR DIGITAL FILTER using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

    clc;
    clear;
    close;
    
    N = 21;               
    wc1 = %pi / 4;        
    wc2 = 3 * %pi / 4;    
    alpha = (N - 1) / 2;  
    
    hd = zeros(1, N);
    for n = 0 : N-1
        if n == alpha then
            hd(n+1) = 1 - ((wc2 - wc1) / %pi);
        else
            hd(n+1) = (sin(wc1 * (n - alpha)) - sin(wc2 * (n - alpha))) / (%pi * (n - alpha));
        end
    end
    
    w = zeros(1, N);
    for n = 0 : N-1
        w(n+1) = 0.54 - 0.46 * cos((2 * %pi * n) / (N - 1));
    end
    
    h = hd .* w;         
    
    [H, w_freq] = frmag(h, 256); 
    
    figure;
    subplot(2, 1, 1);
    plot2d3(0:N-1, h);          
    plot(0:N-1, h, 'ro');       
    xtitle('Impulse Response', 'n', 'h(n)');
    xgrid(1);
    
    subplot(2, 1, 2);
    H_dB = 20 * log10(H);       
    plot(w_freq, H_dB);
    xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
    xgrid(1);


# OUTPUT: 

<img width="1917" height="891" alt="image" src="https://github.com/user-attachments/assets/24c5286a-eb3e-496e-b5e5-21b037b6f2c6" />



# RESULT: 
Thus design of BAND STOP FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.
