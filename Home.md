[[Category:Math]]
__TOC__

==Complexos ==

:<math>z=a+bi = \operatorname{Re}(z) + \operatorname{Im}(z) i</math>

:<math>\bar{z} = \operatorname{Re}(z) - \operatorname{Im}(z) i = a-bi</math>

:<math>r=|z|=\sqrt{z\bar{z}}=\sqrt{a^2+b^2}</math>

:<math>z=r (\cos{\varphi}+i\sin{\varphi}), \begin{cases}\cos{\varphi}=a/r \\ \sin{\varphi}=b/r \end{cases}</math>

:<math>z=r e^{i\varphi}</math>

:<math>\varphi = \operatorname{atan2}(\cos{\varphi}, \sin{\varphi}) =
\begin{cases}
\arctan(\frac{b}{a}) & \mbox{if } a > 0 \\
\arctan(\frac{b}{a}) + \pi & \mbox{if } a < 0  \mbox{ and } b \ge 0\\
\arctan(\frac{b}{a}) - \pi & \mbox{if } a < 0 \mbox{ and } b < 0\\
\frac{\pi}{2} & \mbox{if } a = 0 \mbox{ and } b > 0\\
-\frac{\pi}{2} & \mbox{if } a = 0 \mbox{ and } b < 0\\
\mbox{indeterminate } & \mbox{if } a = 0 \mbox{ and } b = 0
\end{cases}
</math>

:<math>i=\sqrt{-1}</math>

:<math>\begin{align}
i^0 &{}= 1, \quad &
i^1 &{}= i, \quad &
i^2 &{}= -1, \quad &
i^3 &{}= -i, \quad &
i^4 &{}= 1, \quad &
i^5 &{}= i,...
\end{align}</math>

===Addition and subtraction===

Complex numbers are added by adding the real and imaginary parts of the summands. That is to say:

:<math>(a+bi) + (c+di) = (a+c) + (b+d)i</math>

Similarly, subtraction is defined by

:<math>(a+bi) - (c+di) = (a-c) + (b-d)i</math>

===Multiplication===
The multiplication of two complex numbers is defined by the following formula:
:<math>z_1 z_2 = (a+bi) (c+di) = (ac-bd) + (bc+ad)i </math>

ou

:<math>z_1 z_2 = r_1 r_2 e^{i(\varphi_1 + \varphi_2)} = r_1 r_2 (\cos(\varphi_1 + \varphi_2) + i \sin(\varphi_1 + \varphi_2))</math>

===Division===

The division of two complex numbers is defined in terms of complex multiplication, which is described above, and real division.  Where at least one of <i>c</i> and <i>d</i> is non-zero:

:<math>\frac{z_1}{ z_2} = \frac{a + bi}{c + di} = \left({ac + bd \over c^2 + d^2}\right) + \left( {bc - ad \over c^2 + d^2} \right)i</math>

ou

:<math>\frac{z_1}{z_2} = \frac{r_1}{r_2} e^{i(\varphi_1 - \varphi_2)} = \frac{r_1}{r_2} \left(\cos(\varphi_1 - \varphi_2) + i \sin(\varphi_1 - \varphi_2)\right)</math>

Nota:
:<math>z^{-1} = \frac{1}{z} = \frac{\bar{z}}{r^2} = (a + bi)^{-1} = \frac{a-bi}{a^2+b^2} = \left( r e^{i(\varphi)} \right)^{-1} = \frac{1}{r} e^{i(-\varphi)}</math>

===Integer and fractional exponents===

:<math> z^{n}=(r(\cos( \varphi) + \sin( \varphi) i ))^{n} = r^n\,e^{i n\varphi} = r^n\,(\cos( n\varphi) + \sin( n \varphi) i)</math>

:<math>\sqrt[n]{z} = \sqrt[n]r\, e^{i \left(\frac{\varphi+2k\pi}{n}\right)} = \sqrt[n]r \left( \cos \left(\frac{\varphi+2k\pi}{n}\right) + \sin \left(\frac{\varphi+2k\pi}{n}\right) i\right), k = 0..n-1</math>

Casos particulares:

:<math>z^0 = 1</math>

:<math>z^{-1} = \frac{a}{a^2+b^2} + \frac{-b}{a^2+b^2}i</math>

:<math>z^2 = (a^2-3b^2) + 2abi</math>

:<math>z^3 = a(a^2-3b^2) + (-b(b^2-3a^2))i</math>

:<math>\sqrt{a+bi} = \pm (\gamma + \delta i)</math>, em que:
::<math>\gamma = \sqrt{\frac{\sqrt{a^2 + b^2}+a}{2}}</math>
::<math>\delta = \sgn (b) \sqrt{\frac{\sqrt{a^2 + b^2}-a}{2}}</math>

== Complex exponential ==
:<math>w = r e^{i\theta} \equiv r e^{i\theta^*} = a + b i, 
\begin{cases}
r = \sqrt{ a^2 + b^2 } \\
\theta^* = \operatorname{atan2} \left( \frac{a}{r} , \frac{b}{r} \right) \\
\theta = \theta^* + 2\pi s_w
\end{cases}
, s_w \in \mathbb{Z}
</math>

:<math>y = \exp( w ) = \exp(a + b i) = \left(\exp( a )\right) e^{i b} = |y| e^{i b}</math>

:<math>\log(\exp( w )) = \log(\left(\exp( a )\right) e^{i b}) = a + b i, \equiv w</math>.

Notice that this means:
:<math>\exp(w_k) = \exp(r e^{i(\theta + 2\pi k)}) = \exp( w )</math>

Also note that
:<math>\log(y_t) = \log(|y| e^{i(b + 2 \pi t)}) \ne w</math>.

== Complex logarithm ==
:<math>w = r e^{i\theta} = r e^{i(\theta^* + 2 \pi s_w)}</math>

:<math>y = \log( w ) = \log( r ) + \theta i</math>

:<math>exp(y) \equiv w</math>

Seja agora
:<math>w_k = r e^{i(\theta + 2\pi k)} \equiv w</math>

Altough <math>\exp(\log w_k) = w_k \equiv w</math>,

:<math>\log( w_k ) = \log( r ) + (\theta + 2\pi k) i \ne \log( w )</math>

Every complex in the generic form:
:<math>
y = |\log w_k| e^{i( \theta_y + 2\pi t) },
\begin{cases}
|y| = \sqrt{ \log( r )^2 + (\theta + 2\pi k)^2 } \\
\theta_{y,k}^* = \operatorname{atan2} \left( \frac{\theta + 2\pi k}{|y|} , \frac{\log( r )}{|y|} \right) \\
s_y = k \\
\theta_y = \theta_{y,k}^* + 2\pi s_y = \theta_{y,k}^* + 2\pi k
\end{cases}
, \{k,t\} \in \mathbb{Z}
</math>
are possible solutions for <math>y = \log(w)</math>. It includes de main solution for <math>k = 0</math> and <math>t = 0</math>, and the main branch for <math>t = 0</math>.

For every y, <math>exp(y) \equiv w</math>

== Complex exponents with complex bases ==
In order to compute the complex power ''w''<sup>''z''</sup>, write ''w'' in polar form:
:<math>w = r e^{i\theta}</math>

Then
:<math>\log w = \log r + \theta i</math>

and thus
:<math>w^z = e^{z \log w} = e^{z(\log r + \theta i)}</math>

If ''z'' is decomposed as ''c'' + ''di'', then the formula for ''w''<sup>''z''</sup> can be written more explicitly as
:<math>w^z = \left( r^c e^{-d\theta} \right) e^{i (d \log r + c\theta)}</math>

or, using ''w''<sub>k</sub>:
:<math>\log w \equiv \log( w_k ) = \log( r ) + (\theta + 2\pi k) i</math>
:<math>
y = \log( w_k ) = |\log w_k| e^{i (\theta_y + 2\pi t)},
\begin{cases}
|y| = \sqrt{ \log( r )^2 + (\theta + 2\pi k)^2 } \\
\theta_{y,k}^* = \operatorname{atan2} \left( \frac{\theta + 2\pi k}{|y|} , \frac{\log( r )}{|y|} \right) \\
s_y = k \\
\theta_y = \theta_{y,k}^* + 2\pi s_y = \theta_{y,k}^* + 2\pi k
\end{cases}
, \{k, t, s_y\} \in \mathbb{Z}
</math>

:<math>{w_k}^z = e^{z \log w_k} = e^{z \cdot y} = \left( r^c e^{-d (\theta + 2 \pi k)} \right) e^{i (d \log r + c (\theta + 2 \pi k))} = v = |v| e^{\theta_v}, 
\begin{cases}
|v| = r^c e^{-d (\theta + 2 \pi k)} \\
\theta_v = d \log r + c (\theta + 2 \pi k) \\
\theta_v^* = \operatorname{atan2} \left( \frac{\cos(\theta_v)}{|v|} , \frac{\sin(\theta_v)}{|v|} \right) \\
s_v = (\theta_v - \theta_v^*)/ (2 \pi) \\
\end{cases}
, \{k, s_v\} \in \mathbb{Z}
</math>

:<math>({w_k}^z)^{\frac{1}{z}} = r e^{i (\theta + 2\pi k)} = w_k</math>

;Notes:
:<math> i^i = e^{-\left(\frac{1}{2} \pi + 2 \pi k\right)}, k \in \mathbb{Z} </math>

:<math>a \in \mathbb{R}, a^{c+id} =  
\begin{cases}
a^c \, e^{i (d \log a)}, & a > 0 \\
\left( |a|^c \, e^{-d(\pi + 2\pi k)} \right) e^{i (d \log |a| + c(\pi + 2\pi k))}, & a < 0
\end{cases}
</math>

:<math>z \in \mathbb{R}, (w_k)^c =  
r^c e^{i (c(\theta + 2 \pi k))}
</math>

:<math>z \in \mathbb{Z} \land c = 0, {w_k}^z = 
e^{-d (\theta + 2 \pi k)} e^{i (d \log r)}
</math>

==Links==
http://en.wikipedia.org/wiki/Complex_number

http://en.wikipedia.org/wiki/Exponential_function#On_the_complex_plane

http://en.wikipedia.org/wiki/Complex_logarithm#Definition_of_principal_value

http://en.wikipedia.org/wiki/Exponentiation#Powers_of_complex_numbers

