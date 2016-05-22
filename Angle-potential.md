* [Harmonic angle potential](#harmonic-angle-potential)
* [Harmonic cosine angle potential](#harmonic-cosine-angle-potential)
* [Cosine angle potential](#cosine-angle-potential)
* [Quartic angle potential](#quartic-angle-potential)
* [Stillinger-Weber potential (angle term)](#stillinger-weber-potential-angle-term)
* [Screened harmonic potential](#screened-harmonic-potential)

## Angle potential definition
Angle potential calculates the interaction relation of an angle, which was constructed by three atoms. The angle potential is defined as:<br>
![](http://mathurl.com/hbwejfh.png)<br>
where<br>
![](http://mathurl.com/hy2jzdn.png)<br>
![](http://mathurl.com/gp99br2.png)<br>
![](http://mathurl.com/jenssc7.png)<br>
totally three independent parameters at most.<p>

The force (first derivative of potential) and hessian (second derivative of potential) are also provided in the angle potential. By simple call the <i>Force()</i> and <i>Hessian</i> interface directly, it will returns the (<b>f</b><sub>j</sub>, <b>f</b><sub>k</sub>) and (<b>H</b><sub>ij</sub>, <b>H</b><sub>ik</sub>, <b>H</b><sub>jk</sub>). The other force and sub-hessian matrix can be constructed by the outputs. See more in the [derivative section](#the-derivatives-of-angle-potential).<p>

## The derivatives of angle potential
The base class of the angle potential (<i>PotentialAngle</i>) provides an exact derivative interface and a finite difference version interface. For the given implemented angle potentials, all have already implemented the exact derivative relations. If user needs to implement user defined angle potential, complete the <i>ObjectiveFunction()</i> interface at least, the derivative relations will use the finite difference version interface automatically. <p>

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
Current implemented angle potentials are reference from LAMMPS and DL-Poly3.<p>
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

### Quartic angle potential
![](http://mathurl.com/zypkrdr.png)<br>
![](http://mathurl.com/hhf43gr.png)<br>
![](http://mathurl.com/gljgbtj.png)<p>

### Stillinger-Weber potential (angle term)
![](http://mathurl.com/zr7qh22.png)<br>
![](http://mathurl.com/zpt5xly.png)<br>
![](http://mathurl.com/h38fgx8.png)<br>
![](http://mathurl.com/z3vby7s.png)<br>
![](http://mathurl.com/haqucem.png)<br>
![](http://mathurl.com/j8c55uk.png)<br>
![](http://mathurl.com/zgbap9a.png)<br>
![](http://mathurl.com/zzvdwmt.png)<br>
![](http://mathurl.com/jyn73jr.png)<br>
![](http://mathurl.com/jqs4fzl.png)<p>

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

### Screened Vessal potential
