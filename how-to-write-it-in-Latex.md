* how to write the definition with the "name" of it?  
 `\begin{definition}[name]`
***

* how to remove the space of \underbrace  
 `\underbrace{|x|}_{\mathclap{\text{Betrag einer reellen oder komplexer Zahl}}}`

***

* to make cases in equation

   
`  \\ a = \begin{cases}   
	y=0  \\    
	y=1 \\  
	\end{cases}`    
 


* how to find any unknown Symbol in LateX ? easy just draw it :D   
here 
http://detexify.kirelabs.org/classify.html

***
* سهم دلالي
 > \overset{\overset{e stetig}{\downarrow}}{=}
  
***
* add plot
 > \begin{tikzpicture}   
  \begin{axis}  
  \end{axis}  
\end{tikzpicture}  
***
Math mode
The following commands may be used only in math mode to produce accents;

> \hat{o} (circumflex): enter image description here  
> \widehat{oo} (wide version of \hat over several letters): enter image description here  
> \check{o} (vee or check): enter image description here  
> \tilde{o} (tilde) enter image description here  
> \widetilde{oo} (wide tilde) enter image description here  
> \acute{o} (acute accent): enter image description here  
> \grave{o} (grave accent): enter image description here  
> \dot{o} (dot over the letter): enter image description here  
> \ddot{o} (two dots over the letter): enter image description here  
> \breve{o} (breve): enter image description here  
> \bar{o} (macron): enter image description here  
> \vec{o} (vector (arrow) over the letter): enter image description here  
***
writing a lim with two lines under it  
\lim_{\substack{x \to x_0 \\ x > x_0}}{f(x)}  
\sum_{\substack{x \to x_0 \\ x > x_0}}{f(x)}  