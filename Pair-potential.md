* [Harmonic bond potential](#harmonic-bond-potential)
* [Lennard-Jones potential](#lennard-jones-potential)
* [Buckingham potential](#buckingham-potential)
* [Morse potential](#morse-potential)
* [Stillinger-Weber potential (pair term)](#stillinger-weber-potential-pair-term)

## Pair potential
The pair potential is defined as:<br>
![](http://mathurl.com/zrxeqbt.png)<br>
where the <i>r</i><sub>ij</sub> is the distance between atom i and atom j.<br>
![](http://mathurl.com/hy2jzdn.png)<p>

The force acting on atom i and j are:<br>
![](http://mathurl.com/zpaee66.png)<br>
![](http://mathurl.com/hrneoos.png)<br>
in the above relation,<br>
![](http://mathurl.com/gpflwk2.png)<br>
finally,<br>
![](http://mathurl.com/ztpp3af.png)<p>

The hessian matrix between atom i and atom j is:<br>
![](http://mathurl.com/zqpwvbe.png)<br>
where<br>
![](http://mathurl.com/gt736br.png)<br>
finally,<br>
![](http://mathurl.com/hjgvoa8.png)<p>

## Implement pair potentials
### Harmonic bond potential
Harmonic bond potential is defined as:<br>
![](http://mathurl.com/jxq9tdt.png)<br>
The first derivative of harmonic bond potential is:<br>
![](http://mathurl.com/jn4svkw.png)<br>
The second derivative of harmonic bond potential is:<br>
![](http://mathurl.com/jr7nkq3.png)<p>

### Lennard-Jones potential
Lennard-Jones potential is defined as:<br>
![](http://mathurl.com/jtkczwr.png)<br>
The first derivative of Lennard-Jones potential is:<br>
![](http://mathurl.com/h9shrgb.png)<br>
The second derivative of Lennard-Jones potential is:<br>
![](http://mathurl.com/z4gyq6m.png)<p>

### Buckingham potential
Buckingham potential is defined as:<br>
![](http://mathurl.com/hsltvvw.png)<br>
The first derivative of Buckingham potential is:<br>
![](http://mathurl.com/zrflotn.png)<br>
The second derivative of Buckingham potential is:<br>
![](http://mathurl.com/jyfjoye.png)<p>

### Morse potential
Morse potential is defined as:<br>
![](http://mathurl.com/hquv4mr.png)<br>
The first derivative of Morse potential is:<br>
![](http://mathurl.com/hg597at.png)<br>
The second derivative of Morse potential is:<br>
![](http://mathurl.com/gu7jrqw.png)<p>

### Stillinger-Weber potential (pair term)
![](http://mathurl.com/jzq7gnm.png)<br>
![](http://mathurl.com/h9g2pm8.png)<br>
![](http://mathurl.com/ho2vt3p.png)<p>