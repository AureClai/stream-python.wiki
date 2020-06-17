# LWR Model

## Content

- [The three scales of representation](#the-three-scale-oif-representation)
- [Microscopic scale](#microscopic-scale)
- [Macroscopic scale](#mesoscopic-scale)
- [Mesoscopic scale](#macroscopic-scale)
- [References](#references)
- [Contributions](#contributions)

## The three scales of representation

![3 scales](https://github.com/AureClai/stream-python/blob/master/img/3_scales.PNG)

The Lighthill-Whitham-Richards (LWR) [[1]](#1)[[2]](#2) is a traffic model inspired by the fluid dynamics. It consists in an equation of conservation and a Fundamental Diagram. It can be expressed in the three scale of representations.

## Microscopic scale

In this scale, the LWR model aims to estimate the trajectories of the vehicles along the network: ![X(n,t)](<https://render.githubusercontent.com/render/math?math=X(n%2Ct)>). We define the speed of a vehicle ![v](https://render.githubusercontent.com/render/math?math=v) as the partial derivative of the position with respect to the time ![v=\partial_{t}x](https://render.githubusercontent.com/render/math?math=v%3D%5Cpartial_%7Bt%7Dx) and the spacing ![s](https://render.githubusercontent.com/render/math?math=s) as the length between a vehicle and the one directly in front ![s=-\partial_{n}x](https://render.githubusercontent.com/render/math?math=s%3D-%5Cpartial_%7Bn%7Dx). The equation of conservation is based on a property of second order derivatives of function of two variables. It links the partial derivatives of the space and speed as :

![\partial_{n}v + \partial_{t}s = 0](https://render.githubusercontent.com/render/math?math=%5Cpartial_%7Bn%7Dv%20%2B%20%5Cpartial_%7Bt%7Ds%20%3D%200)

The fundamental diagram here is concave can be approximated by a triangle. The traffic states on the right side of the FD are free-flow whereas those on the left side are congested. All the variables describing the FD can be calculated with only 3. Here we have chosen :

- the speed : ![u](https://render.githubusercontent.com/render/math?math=u)
- the jam density : ![k_{x}](https://render.githubusercontent.com/render/math?math=k_%7Bx%7D)
- the maximum wave speed : ![w](https://render.githubusercontent.com/render/math?math=w)

![micro fd](https://github.com/AureClai/stream-python/blob/master/img/fd_lt.png)

## Macroscopic scale

![\partial_{t}k+\partial_{x}q=0](https://render.githubusercontent.com/render/math?math=%5Cpartial_%7Bt%7Dk%2B%5Cpartial_%7Bx%7Dq%3D0)

![macro fd](https://github.com/AureClai/stream-python/blob/master/img/fd_e.png)

## Mesoscopic scale

The equation of conservation links the partial derivatives of the headway _h_ and the pace :

![\partial_{n}p-\partial_{x}h =0](https://render.githubusercontent.com/render/math?math=%5Cpartial_%7Bn%7Dp-%5Cpartial_%7Bx%7Dh%20%3D0)

![meso fd](https://github.com/AureClai/stream-python/blob/master/img/fd_ls.png)

## References

<a id="1">[1]</a> Lighthill, M. J., and Whitham, G. B. On Kinematic Waves. II. A Theory of Traffic Flow on Long Crowded Roads. Proceedings of the Royal Society A : Mathematical, Physical and Engineering Sciences 229, 1178 (may 1955), 317–345.

<a id="2">[2]</a> Richards, P. I. Shock Waves on the Highway. Operations Research 4, 1 (feb 1956), 42–51.

## Contributions

Has contributed to this page :

- Aurélien CLAIRAIS - Cerema - aurelien.clairais@cerema.fr
