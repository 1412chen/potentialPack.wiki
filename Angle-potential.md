* [Harmonic angle potential](#harmonic-angle-potential)
* [Harmonic cosine angle potential](#harmonic-cosine-angle-potential)
* [Cosine angle potential](#cosine-angle-potential)
* [Quartic potential](#quartic-potential)
* [Stillinger-Weber potential (angle term)](#stillinger-weber-potential-angle-term)
* [Screened harmonic potential](#screened-harmonic-potential)
* [Compass potential](#compass-potential)

## Angle potential definition
Angle potential calculates the interaction relation of an angle, which was constructed by three atoms. The angle potential is defined as:<br>
![](http://mathurl.com/hbwejfh.png)<br>
where<br>
![](http://mathurl.com/hy2jzdn.png)<br>
![](http://mathurl.com/gp99br2.png)<br>
![](http://mathurl.com/jenssc7.png)<br>
totally three independent parameters at most.<p>

The force (first derivative of potential) and hessian (second derivative of potential) are also provided in the angle potential. By simple call the <i>Force()</i> and <i>Hessian</i> interfaces directly, they will return the (<b>f</b><sub>j</sub>, <b>f</b><sub>k</sub>) and (<b>H</b><sub>ij</sub>, <b>H</b><sub>ik</sub>, <b>H</b><sub>jk</sub>). The other force (<b>f</b><sub>i</sub>) and sub-hessian matrixes (<b>H</b><sub>ii</sub>, <b>H</b><sub>ji</sub>, <b>H</b><sub>jj</sub>, <b>H</b><sub>ki</sub>, <b>H</b><sub>kj</sub> and <b>H</b></sub>kk</sub>) can be constructed by the outputs. See more in the [derivative section](#the-derivatives-of-angle-potential).<p>

## The derivatives of angle potential
The base class of the angle potential (<i>PotentialAngle</i>) provides an exact derivative interface and a finite difference version interface. For the given implemented angle potentials, all of them have implemented the exact derivative relations and well tested (test_angle.cpp). If user needs to implement user defined angle potential, complete the <i>ObjectiveFunction()</i> interface at least, the derivative relations will use the finite difference version interface automatically. <p>

The force acting on atom <i>i, j ,k</i> are:<br>
![](http://mathurl.com/gn7djyk.png)<br>
![](http://mathurl.com/z325mvz.png)<br>
![](http://mathurl.com/hludbof.png)<br>
where<br>
![](http://mathurl.com/j6bxels.png)<br>
![](http://mathurl.com/zaycddw.png)<br>
![](http://mathurl.com/gtvs27z.png)<br>
![](http://mathurl.com/gl7cmnu.png)<br>
Integrate the above formulas together, we finally have:<br>
![](http://mathurl.com/gvlnded.png)<br>
![](http://mathurl.com/hq7smo7.png)<br>

The sub-hessian matrices are:<br>
![](http://mathurl.com/jetsrlp.png)<br>
![](http://mathurl.com/hdf6ttm.png)<br>
![](http://mathurl.com/ht9hu2r.png)<br>
![](http://mathurl.com/jpbnaoj.png)<br>
![](http://mathurl.com/z79x4ja.png)<br>
![](http://mathurl.com/zkllkwv.png)<br>
![](http://mathurl.com/go2lxem.png)<br>
![](http://mathurl.com/hrfbw2r.png)<br>
![](http://mathurl.com/h64z4rn.png)<br>
where<br>
![](http://mathurl.com/gt736br.png)<br>
![](http://mathurl.com/jasv2nz.png)<br>
![](http://mathurl.com/hbfkxoc.png)<br>
![](http://mathurl.com/z2qtcvd.png)<br>
![](http://mathurl.com/j5b7x2n.png)<br>
![](http://mathurl.com/z6ugjkm.png)<br>
![](http://mathurl.com/hxjjpg3.png)<p>

## Implemented Angle potentials
The implemented angle potentials are referenced from [LAMMPS](http://lammps.sandia.gov/doc/Section_commands.html#angle-style-potentials) and [DL-Poly](http://www.ccp5.ac.uk/DL_POLY_CLASSIC/MANUALS/USRMAN.pdf) manual.<p>

### Harmonic angle potential
![](http://mathurl.com/hyvacxm.png)<br>
![](http://mathurl.com/zdmbzf2.png)<br>
![](http://mathurl.com/jdqmypp.png)<p>

### Harmonic cosine angle potential
![](http://mathurl.com/zo5f56q.png)<br>
![](http://mathurl.com/jl4dv56.png)<br>
![](http://mathurl.com/zkvvrkg.png)<p>

### Cosine angle potential
![](http://mathurl.com/zhd95ra.png)<br>
![](http://mathurl.com/jze7f2o.png)<br>
![](http://mathurl.com/z563une.png)<p>

### Quartic potential
![](http://mathurl.com/zypkrdr.png)<br>
![](http://mathurl.com/hhf43gr.png)<br>
![](http://mathurl.com/gljgbtj.png)<p>

### Stillinger-Weber potential (angle term)
![](http://mathurl.com/zm9vd42.png)<br>
![](http://mathurl.com/gl5grlp.png)<br>
![](http://mathurl.com/zadn7k8.png)<br>
![](http://mathurl.com/hb2g5qm.png)<br>
![](http://mathurl.com/jxtmtma.png)<br>
![](http://mathurl.com/z93r2v9.png)<br>
![](http://mathurl.com/ze3v3o6.png)<br>
![](http://mathurl.com/zw2bg4g.png)<br>
![](http://mathurl.com/hajq8mt.png)<br>
![](http://mathurl.com/z2h2vr2.png)<p>

### Screened harmonic potential
![](http://mathurl.com/zrfdw2o.png)<br>
![](http://mathurl.com/jgvdumw.png)<br>
![](http://mathurl.com/jy8kf8s.png)<br>
![](http://mathurl.com/haposrw.png)<br>
![](http://mathurl.com/gtjx7ee.png)<br>
![](http://mathurl.com/hj7nxje.png)<br>
![](http://mathurl.com/z8efe4q.png)<br>
![](http://mathurl.com/hhvy5l7.png)<br>
![](http://mathurl.com/jv3c2o8.png)<br>
![](http://mathurl.com/hwswx2k.png)<p>

### Compass potential
![](http://mathurl.com/h87gxlu.png)<br>
![](http://mathurl.com/zvgt8xt.png)<br>
![](http://mathurl.com/zndl4kw.png)<br>
![](http://mathurl.com/zno896b.png)<br>
![](http://mathurl.com/jxh2vl9.png)<br>
![](http://mathurl.com/zp4vurs.png)<br>
![](http://mathurl.com/zpa9x4y.png)<br>
![](http://mathurl.com/zo4ud73.png)<p>