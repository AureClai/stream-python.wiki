**DISCLAIMER**
The following partial demonstration has been taken from [[1]](#1) and [[2]](#2). For more information, please read the papers from the provided sources.

---

The mesoscopic resolution of the LWR model consists in solving a Hamilton-Jacobi problem with the Lax-Hopf formulas. The mesoscopic equation of conservation from the [LWR model](https://github.com/AureClai/stream-python/wiki/LWR-Model) is reminded below with the inverse of speed subtituting the pace:

![\partial_{x}h - \partial_{n}(\frac{1}{V(h)})=0](<https://render.githubusercontent.com/render/math?math=%5Cpartial_%7Bx%7Dh%20-%20%5Cpartial_%7Bn%7D(%5Cfrac%7B1%7D%7BV(h)%7D)%3D0>)

Knowing that the headway has been defined has the partial derivative of time with respect to the continuous vehicle index ![h = \partial_{n}T](https://render.githubusercontent.com/render/math?math=h%20%3D%20%5Cpartial_%7Bn%7DT), one can re-write the equation of conservation with respect to the time:

![\partial_{x}T = \frac{1}{V(\partial_{n}T)}](<https://render.githubusercontent.com/render/math?math=%5Cpartial_%7Bx%7DT%20%3D%20%5Cfrac%7B1%7D%7BV(%5Cpartial_%7Bn%7DT)%7D>)

This is known has the Hamilton-Jacobi partial derivatives equations. The purpose of the next steps are to solve this equation for ![T](https://render.githubusercontent.com/render/math?math=T). With the help of the fundamental diagram, we estimate the 2 allowed paths in the mesoscopic plan: ![(n,x)](<https://render.githubusercontent.com/render/math?math=(n%2Cx)>).

![meso fd](https://github.com/AureClai/stream-python/blob/master/img/fd_ls.png)

![paths](https://github.com/AureClai/stream-python/blob/master/img/paths.PNG)

The green path corresponds to the free-flow travel time and follows the free-flow branch of the fundamental diaram. This term is called the **demand time**.

![T^{D}(n,x) = T(n,x-\Delta x)+ \frac{\Delta x}{u}](<https://render.githubusercontent.com/render/math?math=T%5E%7BD%7D(n%2Cx)%20%3D%20T(n%2Cx-%5CDelta%20x)%2B%20%5Cfrac%7B%5CDelta%20x%7D%7Bu%7D>)

The red path corresponds to congested trafic states. It represents the first time available for the vehicle to pass the node according to the congestion downstream. This paths follow the congested branch of the FD and is called the **supply time**.

![T^{S}(n,x) = T(n-k_{x}\Delta x, x+\Delta x) + \frac{\Delta x}{w}](<https://render.githubusercontent.com/render/math?math=T%5E%7BS%7D(n%2Cx)%20%3D%20T(n-k_%7Bx%7D%5CDelta%20x%2C%20x%2B%5CDelta%20x)%20%2B%20%5Cfrac%7B%5CDelta%20x%7D%7Bw%7D>)

According to the theory, the resulting passing time is the maximum between the demand time and the supply time:

![T(n,x) = \max(T^{D}(n,x), T^{S}(n,x))](<https://render.githubusercontent.com/render/math?math=T(n%2Cx)%20%3D%20%5Cmax(T%5E%7BD%7D(n%2Cx)%2C%20T%5E%7BS%7D(n%2Cx))>)

This resolution of the LWR model is the basis of the calculations in Stream.

## References

<a id="1">[1]</a> Laval, J. A., and Leclercq, L. The Hamilton–Jacobi partial differential equation and the three representations of traffic flow. Transportation Research Part B : Methodological 52 (2013), 17–30.

<a id="2">[2]</a> Leclercq, L., and Becarie, C. Meso Lighthill-Whitham and Richards model designed for network applications. In Transportation Research Board 91st Annual Meeting (2012), no. 12-0387.
