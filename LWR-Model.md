# LWR Model

## Content

- [The three scales of representation](#the-three-scale-oif-representation)
- [Macroscopic scale](#macroscopic-scale)
- [Microscopic scale](#microscopic-scale)
- [Mesoscopic scale](#mesoscopic-scale)
- [References](#references)
- [Contributions](#contributions)

## The three scales of representation

[NOT FINISHED]

![3 scales](https://github.com/AureClai/stream-python/blob/master/img/3_scales.PNG)

The Lighthill-Whitham-Richards (LWR) [[1]](#1)[[2]](#2) is a traffic model inspired by the fluid dynamics. It consists in an equation of conservation and a Fundamental Diagram. It can be expressed in the three scale of representations, each aiming to estimate a variable with respect to the 2 remaining.

## Macroscopic scale

The macroscopic scale likens the traffic to a flow. Its consists to estimate the number of vehicles with respect to the location and time ![N(t,x)](<https://render.githubusercontent.com/render/math?math=N(t%2Cx)>). We define here the flow of vehicles as the partial derivative of the number of véhicles with respect to time ![q = \partial_{t}n](https://render.githubusercontent.com/render/math?math=q%20%3D%20%5Cpartial_%7Bt%7Dn) and the density as the partial derivative of the number of vehicles with respect to the location ![k = -\partial_{x}n](https://render.githubusercontent.com/render/math?math=k%20%3D%20-%5Cpartial_%7Bx%7Dn) (the minus here denotes that the vehicles of least indexes are downstream). The conservation equation links those 2 variables as:

![\partial_{t}k+\partial_{x}q=0](https://render.githubusercontent.com/render/math?math=%5Cpartial_%7Bt%7Dk%2B%5Cpartial_%7Bx%7Dq%3D0).

The fundamental diagram here is concave can be approximated by a triangle. The traffic states on the right side of the FD are free-flow whereas those on the left side are congested. All the variables describing the FD can be calculated with only 3. Here we have chosen :

- the free-flow speed : ![u](https://render.githubusercontent.com/render/math?math=u)
- the jam density : ![k_{x}](https://render.githubusercontent.com/render/math?math=k_%7Bx%7D)
- the maximum wave speed : ![w](https://render.githubusercontent.com/render/math?math=w)

![macro fd](https://github.com/AureClai/stream-python/blob/master/img/fd_e.png)

## Microscopic scale

In this scale, the LWR model aims to estimate the trajectories of the vehicles along the network: ![X(n,t)](<https://render.githubusercontent.com/render/math?math=X(n%2Ct)>). We define the speed of a vehicle ![v](https://render.githubusercontent.com/render/math?math=v) as the partial derivative of the position with respect to the time ![v=\partial_{t}x](https://render.githubusercontent.com/render/math?math=v%3D%5Cpartial_%7Bt%7Dx) and the spacing ![s](https://render.githubusercontent.com/render/math?math=s) as the length between a vehicle and the one directly in front ![s=-\partial_{n}x](https://render.githubusercontent.com/render/math?math=s%3D-%5Cpartial_%7Bn%7Dx) (the minus denotes that the leader has a smaller index than the follower). The equation of conservation is based on a property of second order derivatives of function of two variables. It links the partial derivatives of the space and speed as :

![\partial_{n}v + \partial_{t}s = 0](https://render.githubusercontent.com/render/math?math=%5Cpartial_%7Bn%7Dv%20%2B%20%5Cpartial_%7Bt%7Ds%20%3D%200)

The microscopic triangular FD has an open trapezoid shape because of the constant speed when the spacing is above a critical value. The red left line points that the speed is proportional to the spacing. It is maximum when the spacing reach the critical value en 0 when the vehicles are close to each other (ex. traffic light).

![micro fd](https://github.com/AureClai/stream-python/blob/master/img/fd_lt.png)

## Mesoscopic scale

The mesoscopic can be defined as an intermediate level between microscopic and macroscopic. The vehicles are disagregated but only the passing times at certain locations are calculated: ![T(n,x)](<https://render.githubusercontent.com/render/math?math=T(n%2Cx)>). We define here the pace as the inverse of speed characterised as the partial derivative of time with respect to the space ![p = \partial_{x} t](https://render.githubusercontent.com/render/math?math=p%20%3D%20%5Cpartial_%7Bx%7D%20t) and the headway, time separating two vehicles at fixed location, as the partial derivative of time with respect to the number of vehicles ![h = \partial_{n} t](https://render.githubusercontent.com/render/math?math=h%20%3D%20%5Cpartial_%7Bn%7D%20t) (no minus here because the vehicles of least indexes goes first). The mesoscopic equation of conservation links the partial derivatives of the headway and the pace as:

![\partial_{n}p-\partial_{x}h =0](https://render.githubusercontent.com/render/math?math=%5Cpartial_%7Bn%7Dp-%5Cpartial_%7Bx%7Dh%20%3D0).

Because of the sign of the relation in the equation of conservation, the FD diagram has convex shape. It seems coherent as 0 speed corresponds to infinite pace and 0 flow to infinite headway.

![meso fd](https://github.com/AureClai/stream-python/blob/master/img/fd_ls.png)

The shape of the FD enables both the microscopic and macroscopic partial derivative equations problems with a [Godunov's scheme](https://en.wikipedia.org/wiki/Godunov%27s_scheme) but the non finite branches on the mesoscopic FD prevent the use of such a method. To solve the mesoscopic partial derivative equation problem, one can use to solve the relevant [Hamilton-Jacobi equation](https://en.wikipedia.org/wiki/Hamilton%E2%80%93Jacobi_equation). Note that the problems associated with the 2 other scales can also be solved with this method as in [[3]](#3) and [[4]](#4).

## References

<a id="1">[1]</a> Lighthill, M. J., and Whitham, G. B. On Kinematic Waves. II. A Theory of Traffic Flow on Long Crowded Roads. Proceedings of the Royal Society A : Mathematical, Physical and Engineering Sciences 229, 1178 (may 1955), 317–345.

<a id="2">[2]</a> Richards, P. I. Shock Waves on the Highway. Operations Research 4, 1 (feb 1956), 42–51.

<a id="3">[3]</a> Laval, J. A., and Leclercq, L. The Hamilton–Jacobi partial differential equation and the three representations of traffic flow. Transportation Research Part B : Methodological 52 (2013), 17–30.

<a id="4">[4]</a> Leclercq, L., and Becarie, C. Meso Lighthill-Whitham and Richards model designed for network applications. In Transportation Research Board 91st Annual Meeting (2012), no. 12-0387.

## Contributions

Has contributed to this page :

- Aurélien CLAIRAIS - Cerema - aurelien.clairais@cerema.fr
