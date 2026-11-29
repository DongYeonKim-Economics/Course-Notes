```latex
\documentclass[11pt,a4paper]{article}
\usepackage{kotex,amsmath,amssymb,bm,booktabs,array,tabularx,geometry,tikz,pgfplots,caption,subcaption,hyperref,xcolor}
\usetikzlibrary{arrows.meta,positioning,calc}
\pgfplotsset{compat=1.18}
\geometry{margin=23mm}
\setlength{\parindent}{0pt}\setlength{\parskip}{5pt}
\renewcommand{\arraystretch}{1.35}
\definecolor{H}{HTML}{2563EB}\definecolor{S}{HTML}{B45309}\definecolor{C}{HTML}{0D9488}\definecolor{A}{HTML}{64748B}
\hypersetup{colorlinks=true,linkcolor=H,urlcolor=H}
\newcommand{\R}{\mathbb R}
\newcommand{\dd}{\mathrm d}
\tikzset{b/.style={draw=A,rounded corners=3pt,align=center,text width=11.5cm,inner sep=7pt},d/.style={draw=A,rounded corners=3pt,align=center,text width=5.8cm,inner sep=7pt},a/.style={-{Stealth},draw=A,thick},hb/.style={d,draw=H,fill=H!4},sb/.style={d,draw=S,fill=S!4}}
\newcommand{\compgraph}[1]{%
\begin{tikzpicture}
\begin{axis}[width=\linewidth,height=6.7cm,axis lines=left,xlabel={$x_1$},ylabel={$x_2$},xmin=0,xmax=17,ymin=0,ymax=9,xtick={4,8,16},ytick={4,8},samples=160, tick label style={font=\scriptsize},label style={font=\small}]
\addplot[A,thick,domain=0:8]{8-x};
\addplot[C,thick,domain=0:16]{8-.5*x};
\addplot[A,domain=1.78:17]{16/x};
\addplot[C,domain=3.56:17]{32/x};
\coordinate (a) at (axis cs:4,4);\coordinate (c) at (axis cs:8,4);
\ifnum#1=1
\addplot[H,thick,dashed,domain=0:11.3137085]{5.65685425-.5*x};
\coordinate (b) at (axis cs:5.65685425,2.82842712);
\fill[H] (b) circle(2pt);\node[below right,H,font=\small] at (b) {$H$};
\draw[-{Stealth},H,thick] (a)--(b);
\else
\addplot[S,thick,dashed,domain=0:12]{6-.5*x};
\addplot[S,domain=2:17]{18/x};
\coordinate (b) at (axis cs:6,3);
\fill[S] (b) circle(2pt);\node[below right,S,font=\small] at (b) {$S$};
\draw[-{Stealth},S,thick] (a)--(b);
\fi
\draw[-{Stealth},C,thick] (b)--(c);
\fill[A] (a) circle(2pt);\fill[C] (c) circle(2pt);
\node[above left,font=\small] at (a) {$A$};\node[above right,C,font=\small] at (c) {$C$};
\node[A,font=\scriptsize] at (axis cs:14,0.75) {$U^0$};\node[C,font=\scriptsize] at (axis cs:14,2.65) {$U^1$};
\end{axis}\end{tikzpicture}}
\title{\textbf{Consumer Theory}\\\large Duality, Compensation, and the Slutsky Equation}
\author{}\date{}
\begin{document}
\maketitle
\setcounter{tocdepth}{1}
\tableofcontents
\clearpage
\section{전체 구조도 (Overall Structure)}
소비자 쌍대성은 효용극대화와 지출최소화를 연결한다. 가격변화에 따른 소득 보상과 보상수요를 도출하고, 가격효과를 대체효과와 소득효과로 분해한다. 아래 구조도는 이 논리적 연결을 정리한다.
\begin{center}
\begin{tikzpicture}[node distance=8mm]
\node[b] (u) {\textbf{Preferences}\\ Direct Utility $u(x)$};
\node[d,below=of u,xshift=-3.5cm] (max) {\textbf{Utility Maximization}\\ $\max_x u(x)$, $p^\top x\leq m$};
\node[d,below=of u,xshift=3.5cm] (min) {\textbf{Expenditure Minimization}\\ $\min_x p^\top x$, $u(x)\geq\bar u$};
\draw[a](u.south)--++(0,-.2)-|(max.north);\draw[a](u.south)--++(0,-.2)-|(min.north);
\node[d,below=of max] (v) {Indirect Utility $v(p,m)$};
\node[d,below=of min] (e) {Expenditure $e(p,\bar u)$};
\draw[a](max)--(v);\draw[a](min)--(e);
\draw[{Stealth}-{Stealth},thick] (v.east)--node[above,font=\tiny]{Inverse}(e.west);
\node[d,below=of v] (x) {Marshallian Demand $x(p,m)$};
\node[d,below=of e] (h) {Hicksian Demand $h(p,\bar u)$};
\draw[a](v)--node[right,font=\scriptsize]{Roy}(x);\draw[a](e)--node[right,font=\scriptsize]{Shephard}(h);
\node[b,below=25mm of u,yshift=-47mm] (id) {\textbf{Duality Identities} (fixed $p$)\\ $e(p,v(p,m))=m,\quad v(p,e(p,\bar u))=\bar u$\\ $x(p,m)=h(p,v(p,m)),\quad h(p,\bar u)=x(p,e(p,\bar u))$};
\draw[a](x.south)--++(0,-.2)-|(id.north);\draw[a](h.south)--++(0,-.2)-|(id.north);
\node[b,below=of id] (p) {\textbf{Price Change} $p_1^1<p_1^0$};\draw[a](id)--(p);
\node[b,below=of p] (comp) {\textbf{Compensation} : 소득을 얼마나 조정하는가?};\draw[a](p)--(comp);
\end{tikzpicture}
\end{center}
\clearpage
\begin{center}
\begin{tikzpicture}[node distance=6mm]
\node[b](c){\textbf{Compensation} : 소득 조정};
\node[hb,below=of c,xshift=-3.5cm](hc){Hicksian Compensation\\ $m^H=e(p^1,u^0)$};
\node[sb,below=of c,xshift=3.5cm](sc){Slutsky Compensation\\ $m^S=(p^1)^\top x^0$};
\draw[a](c.south)--++(0,-.15)-|(hc.north);\draw[a](c.south)--++(0,-.15)-|(sc.north);
\node[hb,below=of hc](hd){Compensated Demand\\ $x^H=x(p^1,m^H)=h(p^1,u^0)$};
\node[sb,below=of sc](sd){Compensated Demand\\ $x^S=x(p^1,m^S)$};
\draw[a](hc)--(hd);\draw[a](sc)--(sd);
\node[hb,below=of hd](hs){Substitution Effect\\ $x^H-x^0$};\node[sb,below=of sd](ss){Substitution Effect\\ $x^S-x^0$};
\draw[a](hd)--(hs);\draw[a](sd)--(ss);
\node[hb,below=of hs](hi){Income Effect\\ $x^1-x^H$};\node[sb,below=of ss](si){Income Effect\\ $x^1-x^S$};
\draw[a](hs)--(hi);\draw[a](ss)--(si);
\node[b,below=of $(hi.south)!0.5!(si.south)$](t){\textbf{Total Price Effect}\\ $x^1-x^0=SE^H+IE^H=SE^S+IE^S$};
\draw[a](hi.south)--++(0,-.15)-|(t.north);\draw[a](si.south)--++(0,-.15)-|(t.north);
\node[b,below=of t](eq){\textbf{Slutsky Equation}\\ $\displaystyle\frac{\partial x_i}{\partial p_j}=\frac{\partial h_i}{\partial p_j}-x_j\frac{\partial x_i}{\partial m}$};\draw[a](t)--(eq);
\node[b,below=of eq](mat){\textbf{Slutsky Matrix}\\ $S=D_ph=D^2_{pp}e=D_px+D_mx\,x^\top$};\draw[a](eq)--(mat);
\node[b,below=of mat](prop){Symmetry $S=S^\top$; Negative Semidefiniteness $z^\top Sz\leq0$\\ Own-price $S_{ii}\leq0$; Homogeneity $Sp=0$};\draw[a](mat)--(prop);
\node[b,below=of prop](integ){\textbf{Integrability}\\ $x(p,m)\longrightarrow e(p,u)\longrightarrow v(p,m)\longrightarrow u(x)$};\draw[a](prop)--(integ);
\end{tikzpicture}
\end{center}
\clearpage
\section{Consumer Duality (소비자 쌍대성)}
동일한 선호관계를 두 가지 최적화 문제로 표현한다. 이하에서는 양의 가격, 국소적 비포화성 및 필요한 해의 존재·유일성·미분 가능성을 전제로 한다.
\subsection{Utility Maximization}
\[v(p,m)=\max_{x\geq0}\{u(x):p^\top x\leq m\}.\]
최댓값은 간접효용함수 $v(p,m)$이며, 최적해는 Marshallian Demand $x(p,m)$이다. Roy's Identity로 수요를 복원한다.
\[\boxed{x_i(p,m)=-\frac{v_{p_i}(p,m)}{v_m(p,m)}}\]
\subsection{Expenditure Minimization}
\[e(p,\bar u)=\min_{x\geq0}\{p^\top x:u(x)\geq\bar u\}.\]
최솟값은 지출함수 $e(p,\bar u)$이며, 최적해는 Hicksian Demand $h(p,\bar u)$이다. Shephard's Lemma에 의해
\[\boxed{h_i(p,\bar u)=\frac{\partial e(p,\bar u)}{\partial p_i}}\]
\subsection{Inverse Relationship (역함수 관계)}
가격 $p$를 고정하면 간접효용함수와 지출함수는 서로 역함수이다. $v_p(m):=v(p,m)$, $e_p(u):=e(p,u)$라고 하면 $e_p=v_p^{-1}$이다.
\[m\xrightarrow{v(p,\cdot)}u\xrightarrow{e(p,\cdot)}m,\qquad u\xrightarrow{e(p,\cdot)}m\xrightarrow{v(p,\cdot)}u.\]
\[\boxed{e(p,v(p,m))=m}\qquad\boxed{v(p,e(p,u))=u}\]
\subsection{Demand Identities}
소득과 효용을 일치시키면 두 수요함수는 동일한 최적 소비묶음을 산출한다.
\[\boxed{x(p,m)=h(p,v(p,m))}\qquad\boxed{h(p,u)=x(p,e(p,u))}\]
\begin{center}\begin{tabularx}{\linewidth}{lXX}\toprule 구분&Marshallian Demand&Hicksian Demand\\\midrule 최적화&효용극대화&지출최소화\\ 독립변수&$(p,m)$&$(p,u)$\\ 고정 대상&명목소득&효용\\ 가격반응&대체효과와 소득효과&대체효과\\ 도출 방법&Roy's Identity&Shephard's Lemma\\\bottomrule\end{tabularx}\end{center}
\clearpage
\section{Compensation and Compensated Demand}
\subsection{보상과 보상수요의 차이}
\textbf{보상(Compensation)은 소득의 조정이고, 보상수요(Compensated Demand)는 조정된 소득에서 선택하는 최적 소비묶음이다.} 보상은 화폐 단위, 보상수요는 재화의 수량 단위로 측정한다.
\[p^0\longrightarrow p^1\quad\longrightarrow\quad \Delta m^c=m^c-m^0\quad\longrightarrow\quad x^c=x(p^1,m^c).\]
\subsection{Hicks와 Slutsky의 그래프 비교}
재화 1의 가격만 하락한다($p_1^1<p_1^0$). 재화 2의 가격과 실제 명목소득은 일정하다. 새로운 예산선은 완만해진다.
\begin{center}
\begin{minipage}[t]{.49\linewidth}\centering\textbf{Hicksian Compensation}\par\compgraph{1}\par 기존 무차별곡선에 접하도록 보상 예산선을 이동한다.\end{minipage}\hfill
\begin{minipage}[t]{.49\linewidth}\centering\textbf{Slutsky Compensation}\par\compgraph{2}\par 기존 소비점 $A$를 통과하도록 보상 예산선을 이동한다.\end{minipage}
\captionof{figure}{재화 1 가격 하락에 따른 두 보상 방식의 비교. 회색: 최초 상태, 파랑/주황: 보상 상태, 녹색: 최종 상태.}
\end{center}
$A$는 최초 소비점, $H$와 $S$는 각각 힉스 및 슬러츠키 보상수요, $C$는 최종 소비점이다. 두 보상 예산선의 기울기는 동일하지만 위치가 다르다.
\section{Compensation (보상)}
최초 상태를 $x^0=x(p^0,m^0)$, $u^0=v(p^0,m^0)=u(x^0)$라 하자.
\subsection{Hicksian Compensation}
새로운 가격에서 기존 효용을 유지하는 데 필요한 최소 소득을 구한다.
\[\boxed{m^H=e(p^1,u^0)}\qquad\boxed{\Delta m^H=e(p^1,u^0)-m^0}\]
재화 1의 가격이 하락하면 기존 효용을 달성하는 최소 지출은 감소하거나 일정하게 유지된다. 따라서 소득 일부를 회수할 수 있다.
\subsection{Slutsky Compensation}
새로운 가격에서 기존 소비묶음을 구입할 수 있도록 소득을 조정한다.
\[\boxed{m^S=(p^1)^\top x^0}\]
최초 예산소진 $m^0=(p^0)^\top x^0$에 의해,
\[\boxed{\Delta m^S=(p^1-p^0)^\top x^0=(\Delta p)^\top x^0}\]
재화 1의 가격만 변하면 $\Delta m^S=x_1^0\Delta p_1$이다. 효용함수 없이 기존 소비묶음과 가격변화만으로 보상액을 계산할 수 있다.
\subsection{두 보상의 크기}
\[\boxed{m^H=e(p^1,u^0)\leq (p^1)^\top x^0=m^S}\]
기존 소비묶음은 목표 효용을 달성하는 하나의 가능한 묶음이지만 새로운 가격에서 지출을 최소화하는 묶음일 필요는 없기 때문이다.
\section{Compensated Demand (보상수요)}
\subsection{Hicksian Compensated Demand}
힉스 보상 후 소득을 Marshallian Demand에 대입하면 쌍대성에 의해
\[\boxed{x^H=x(p^1,e(p^1,u^0))=h(p^1,u^0)}\]
이며 $u(x^H)=u(x^0)$이다. 따라서 힉스 보상수요는 지출최소화 문제에서 도출한 Hicksian Demand와 같다.
\subsection{Slutsky Compensated Demand}
\[\boxed{x^S=x(p^1,(p^1)^\top x^0)}\]
기존 묶음은 구매 가능하지만 반드시 선택되지는 않는다. 새로운 상대가격에서 다시 효용을 극대화하므로 $u(x^S)\geq u(x^0)$이다. 일반적으로 보상수요는 Hicksian Demand를 뜻하지만 유한한 가격변화에서는 두 보상수요를 구분한다.
\clearpage
\section{Substitution Effect and Income Effect}
가격효과는 상대가격의 변화에 따른 대체효과와 구매력 변화에 따른 소득효과로 분해된다. 실제 최종 수요를 $x^1=x(p^1,m^0)$라 하자.
\subsection{Hicksian Decomposition}
\begin{center}\begin{minipage}{.68\linewidth}\centering\compgraph{1}\end{minipage}\captionof{figure}{$A\to H$: 대체효과, $H\to C$: 소득효과.}\end{center}
\[SE^H=x^H-x^0,\qquad IE^H=x^1-x^H.\]
\[\boxed{x^1-x^0=(x^H-x^0)+(x^1-x^H)}\]
힉스 대체효과는 동일한 무차별곡선 위의 이동이다. 소득효과는 새로운 가격에서의 소득확장경로(ICC)를 따른다.
\clearpage
\subsection{Slutsky Decomposition}
\begin{center}\begin{minipage}{.68\linewidth}\centering\compgraph{2}\end{minipage}\captionof{figure}{$A\to S$: 대체효과, $S\to C$: 소득효과.}\end{center}
\[SE^S=x^S-x^0,\qquad IE^S=x^1-x^S.\]
\[\boxed{x^1-x^0=(x^S-x^0)+(x^1-x^S)}\]
보상 방식에 따라 각 효과의 크기는 다르지만 총가격효과는 같다.
\[\boxed{TE=SE^H+IE^H=SE^S+IE^S}\]
\section{Slutsky Equation}
\subsection{두 보상 방식의 일차적 동등성}
유한한 가격변화에서는 두 방식이 다르지만 최초 가격에서의 일계미분은 같다. Shephard's Lemma 및 쌍대성에 의해
\[\dd m^H=D_pe\,\dd p=h^\top\dd p=x^\top\dd p=\dd m^S.\]
이는 최초 최적점 주변에서 두 보상 방식이 일차적으로 일치한다는 의미이다.
\subsection{Slutsky Equation의 도출}
쌍대성 항등식 $h_i(p,u)=x_i(p,e(p,u))$를 효용을 고정하여 가격 $p_j$에 대해 미분한다.
\[\frac{\partial h_i}{\partial p_j}=\frac{\partial x_i}{\partial p_j}+\frac{\partial x_i}{\partial m}\frac{\partial e}{\partial p_j}.\]
Shephard's Lemma와 $u=v(p,m)$에서의 쌍대성에 의해 $e_{p_j}=h_j=x_j$이므로,
\[\boxed{\underbrace{\frac{\partial x_i}{\partial p_j}}_{\text{Price Effect}}=\underbrace{\frac{\partial h_i}{\partial p_j}}_{\text{Substitution Effect}}-\underbrace{x_j\frac{\partial x_i}{\partial m}}_{\text{Income Effect Term}}}\]
\subsection{Own-Price Effect}
$i=j$이면 보상 자기 가격효과는 비양수이다. 소득효과 항의 부호는 재화의 성격에 따라 달라진다.
\begin{center}\begin{tabular}{lccc}\toprule 재화&대체효과&소득효과 항&총 가격미분\\\midrule Normal&$\leq0$&$\leq0$&$\leq0$\\ Inferior&$\leq0$&$\geq0$&불확정\\ Giffen&$\leq0$&$\geq0$&$>0$\\\bottomrule\end{tabular}\end{center}
기펜재는 소득효과가 대체효과를 압도하는 열등재이다. 위 표는 가격에 대한 미분의 부호이며 가격 하락에 따른 소비량 변화 방향은 반대이다.
\section{Slutsky Matrix}
\subsection{정의와 각 원소의 의미}
모든 재화의 보상 가격반응을 하나의 행렬에 모은 것이 Slutsky Matrix이다. 행은 수요가 반응하는 재화, 열은 가격이 변화하는 재화이다.
\[\boxed{S=D_ph=\begin{bmatrix}h_{1,p_1}&h_{1,p_2}\\h_{2,p_1}&h_{2,p_2}\end{bmatrix}}\]
\begin{center}\begin{tikzpicture}
\node at (2,3.2){$p_1$};\node at (5,3.2){$p_2$};\node at (0,2){$h_1$};\node at (0,0){$h_2$};
\foreach \x/\y/\t/\col in {2/2/11/H,5/2/12/S,2/0/21/S,5/0/22/H}{\node[draw=\col,fill=\col!8,minimum width=2.7cm,minimum height=1.6cm,align=center] at (\x,\y){$S_{\t}$};}
\end{tikzpicture}\end{center}
대각원소 $S_{11},S_{22}$는 자기 가격 대체효과, 비대각원소 $S_{12},S_{21}$은 교차 가격 대체효과이다. 예컨대 $S_{21}$은 재화 1의 가격이 변할 때 재화 2의 보상수요가 얼마나 변하는지 나타낸다. 일반적으로 $n$개 재화에서는 $S$가 $n\times n$ 행렬이다.
\subsection{Marshallian Demand를 이용한 표현}
효용을 직접 관찰하기 어렵지만 Marshallian Demand를 추정하면 보상 가격반응을 계산할 수 있다.
\[\boxed{S_{ij}=\frac{\partial x_i}{\partial p_j}+x_j\frac{\partial x_i}{\partial m}}\]
\[\boxed{S=D_px+D_mx\,x^\top}\]
두 재화의 경우
\[S=\begin{bmatrix}x_{1,p_1}&x_{1,p_2}\\x_{2,p_1}&x_{2,p_2}\end{bmatrix}+\begin{bmatrix}x_{1,m}\\x_{2,m}\end{bmatrix}\begin{bmatrix}x_1&x_2\end{bmatrix}.\]
첫 항은 대체효과와 소득효과를 포함하는 가격반응 행렬이며, 두 번째 항은 소득효과를 제거하기 위한 보정항이다.
\subsection{Rank-One Income Effect Correction}
$D_mx$는 $n\times1$ 벡터이며 $x^\top$은 $1\times n$ 벡터이다. 외적의 계수는 최대 1이다.
\[\operatorname{rank}(D_mx\,x^\top)\leq1,\qquad (D_mx\,x^\top)\dd p=D_mx(x^\top\dd p).\]
여러 가격변화가 하나의 소득 보상액 $x^\top\dd p$로 집약되고, 여기에 소득반응 벡터를 곱하면 모든 재화의 보정항을 구한다.
\subsection{Expenditure Function과의 관계}
\[e(p,u)\xrightarrow{\text{Shephard}}h_i=\frac{\partial e}{\partial p_i}\xrightarrow{\text{Differentiation}}S_{ij}=\frac{\partial^2e}{\partial p_j\partial p_i}.\]
\[\boxed{S=D_ph=D^2_{pp}e}\]
즉 Slutsky Matrix는 지출함수의 가격에 대한 Hessian이다.
\section{Properties of the Slutsky Matrix}
\subsection{Symmetry (대칭성)}
지출함수가 가격에 대해 두 번 연속 미분 가능하면 Young's Theorem에 의해 혼합편미분의 순서를 교환할 수 있다.
\[S_{ij}=\frac{\partial^2e}{\partial p_j\partial p_i}=\frac{\partial^2e}{\partial p_i\partial p_j}=S_{ji}.\]
\[\boxed{S=S^\top}\]
이는 교차 보상 가격반응이 동일하다는 의미이다. Marshallian 가격반응 자체는 대칭일 필요가 없다.
\subsection{Negative Semidefiniteness (음의 준정부호성)}
효용을 고정하면 지출함수는 각 소비묶음의 선형 구매비용 $p^\top x$의 점별 최솟값이다. 선형함수들의 하위포락선은 오목하다.
\[e(\theta p^a+(1-\theta)p^b,u)\geq\theta e(p^a,u)+(1-\theta)e(p^b,u).\]
\begin{center}\begin{tikzpicture}\begin{axis}[width=9cm,height=5.5cm,axis lines=left,xlabel={$p_1$},ylabel={$e(p,u)$},xmin=0,xmax=8,ymin=0,ymax=8,xtick=\empty,ytick=\empty,samples=100]
\addplot[A,dashed,domain=0:8]{.8+1.2*x};\addplot[A,dashed,domain=0:8]{2.2+.65*x};\addplot[A,dashed,domain=0:8]{4+.25*x};\addplot[H,very thick,domain=0:8]{min(min(.8+1.2*x,2.2+.65*x),4+.25*x)};
\end{axis}\end{tikzpicture}\captionof{figure}{선형 구매비용 함수들의 하위포락선 (개념도).}\end{center}
따라서 두 번 미분 가능한 경우 Hessian은 음의 준정부호이다.
\[\boxed{z^\top Sz\leq0\quad\forall z\in\R^n}\]
경제학적으로 가격변화와 보상수요 변화의 내적이 비양수라는 뜻이다. $\dd h=S\dd p$이므로
\[\boxed{(\dd p)^\top\dd h=(\dd p)^\top S\dd p\leq0}.\]
모든 행렬 원소가 음수라는 뜻은 아니다. 일반적으로 교차 가격 대체효과는 양수 또는 음수일 수 있다.
\subsection{Nonpositive Own-Price Effect}
재화 1의 가격만 변화하는 방향 $z=(a,0)^\top$을 선택하면 $z^\top Sz=S_{11}a^2\leq0$이다. 따라서
\[\boxed{S_{ii}=\frac{\partial h_i}{\partial p_i}\leq0}.\]
힉스 수요곡선은 자기 가격에 대해 우상향할 수 없다.
\begin{center}\begin{tikzpicture}\begin{axis}[width=8cm,height=5.5cm,axis lines=left,xlabel={$x_1$},ylabel={$p_1$},xmin=0,xmax=10,ymin=0,ymax=2.5,xtick={4,5.656854},xticklabels={$h_1^0$,$h_1^1$},ytick={.5,1},yticklabels={$p_1^1$,$p_1^0$},samples=150]
\addplot[H,very thick,domain=2.53:10]{16/(x*x)};\draw[A,dashed](axis cs:0,1)--(axis cs:4,1)--(axis cs:4,0);\draw[A,dashed](axis cs:0,.5)--(axis cs:5.656854,.5)--(axis cs:5.656854,0);\addplot[only marks,H] coordinates{(4,1)(5.656854,.5)};
\end{axis}\end{tikzpicture}\captionof{figure}{재화 1 가격 하락에 따른 Hicksian Demand의 증가.}\end{center}
\subsection{Homogeneity and Singularity}
모든 가격을 동일 비율로 변화시키면 상대가격이 변하지 않으므로 $h(tp,u)=h(p,u)$ ($t>0$)이다. Euler's Theorem에 의해
\[\sum_j p_j\frac{\partial h_i}{\partial p_j}=0,\qquad\boxed{Sp=0}.\]
$p\ne0$이므로 $\det S=0$, $\operatorname{rank}(S)\leq n-1$이다. 모든 가격이 비례적으로 변하는 방향에는 대체효과가 없기 때문에 음의 정부호가 아닌 음의 준정부호이다.
\subsection{간단한 행렬 예시}
\[S=\begin{bmatrix}-2&2\\2&-2\end{bmatrix}.\]
대칭이며 대각성분은 $-2$이다. 임의의 $z=(a,b)^\top$에 대해
\[z^\top Sz=-2a^2+4ab-2b^2=-2(a-b)^2\leq0.\]
$p=(1,1)^\top$이면 $Sp=0$이고 행렬식은 0이다. 고유값은 $0,-4$이므로 음의 준정부호이지만 음의 정부호는 아니다.
\section{Slutsky Matrix and Integrability}
지금까지는 효용함수로부터 수요함수를 도출했다. 적분가능성 문제는 반대로 관찰된 수요함수로부터 그 행동과 일치하는 선호관계를 복원할 수 있는지 묻는다.
\[u(x)\longrightarrow x(p,m)\qquad\text{vs.}\qquad x(p,m)\longrightarrow u(x).\]
수요의 비음수성, 예산소진, 0차 동차성과 적절한 정칙성 조건에 더해 Slutsky Matrix의 대칭성과 음의 준정부호성이 필요하다. 적절한 조건하에서 다음 편미분방정식을 풀어 지출함수를 복원한다.
\[\boxed{\frac{\partial e(p,u)}{\partial p_i}=x_i(p,e(p,u))}\]
\begin{center}\begin{tikzpicture}[node distance=5mm]
\node[b](x){Observed Demand $x(p,m)$};\node[b,below=of x](s){Construct $S=D_px+D_mx\,x^\top$};\node[b,below=of s](r){Check Slutsky Restrictions: $S=S^\top,\ z^\top Sz\leq0$};\node[b,below=of r](e){Solve Integrability Equations $\longrightarrow e(p,u)$};\node[b,below=of e](v){Inverse Relationship $\longrightarrow v(p,m)$};\node[b,below=of v](u){Recover Preferences $\longrightarrow u(x)$};\draw[a](x)--(s);\draw[a](s)--(r);\draw[a](r)--(e);\draw[a](e)--(v);\draw[a](v)--(u);
\end{tikzpicture}\end{center}
\section{Consumer Duality and Welfare Analysis}
수요분석은 가격변화에 따른 소비량의 변화를 측정하고, 후생분석은 효용의 변화를 화폐로 측정한다. $u^0=v(p^0,m^0)$, $u^1=v(p^1,m^0)$로 정의하고 후생 증가가 양수가 되는 부호 관례를 사용한다.
\subsection{Compensating Variation (CV)}
새로운 가격에서 기존 효용으로 돌아가기 위해 회수할 수 있는 소득이다.
\[\boxed{CV=e(p^1,u^1)-e(p^1,u^0)=m^0-e(p^1,u^0)}\]
따라서 $CV=-\Delta m^H$이다.
\subsection{Equivalent Variation (EV)}
기존 가격에서 새로운 효용을 달성하는 데 필요한 추가 소득이다.
\[\boxed{EV=e(p^0,u^1)-e(p^0,u^0)=e(p^0,u^1)-m^0}\]
CV와 EV는 평가 기준 가격이 다르며, 둘 다 지출함수에 기반한다. EV는 Slutsky Compensation이 아니다.
\par\smallskip\noindent\textbf{Reference:} Varian, H. R. (1992). \textit{Microeconomic Analysis}, 3rd ed. W. W. Norton. Chapters 7--8.
\end{document}
```
