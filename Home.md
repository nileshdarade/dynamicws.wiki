Welcome to the dynamicws wiki!

<div dir="ltr" style="text-align: left;" trbidi="on">
<br />
<blockquote class="tr_bq" style="text-align: left;">
<div style="text-align: left;">
<span style="font-family: &quot;arial&quot; , &quot;helvetica&quot; , sans-serif; font-size: large;"><b><i>Dynamic Web Services</i></b></span></div>
</blockquote>
<div style="text-align: left;">
<br /></div>
<br />
<b>Five years back one of my co-developer always asks me this question, wouldn't life will lot easier if we have a way to deploy code at runtime on production/staging???&nbsp;</b><br />
<b><br /></b>
<b>Back then deploying app on production/staging/qa itself was hell job and today condition is just improved but still ... problem :) </b>
<br />
<br />
So the discussion is how can we deploy code on server runtime. Back then we talked couple of approach but result was not expected!
<br />
<br />
Today, I decided to write something. Approach to test/deploy piece of code on qa/staging/production runtime without shutting down the server.


<br />
<br />
I decided to write POC, here it is:&nbsp;<a href="https://github.com/nileshdarade/dynamicws">https://github.com/nileshdarade/dynamicws</a><br />
<br />
Basically use case is:<br />
<br />
Server is running on staging/production and you want to quick release of API but scared to make change and release it as you need to take server down to test it.<br />
<br />
This is the scary part, People hate down town. You don't want server to down for testing! Isn't better you can test an API in production before release it on production!<br />
<br />
If you know what I mean developers, here is way you can test your API on production before releasing on production :)<br />
<br />
Here is the code:<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://4.bp.blogspot.com/-Zuf8l1we21c/V4BwbMV3enI/AAAAAAAAkN0/z-cZdXeU82AOrI8wiZmYNPfZHHPfXK9lgCLcB/s1600/Desctop%2Bscreenshot.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="387" src="https://4.bp.blogspot.com/-Zuf8l1we21c/V4BwbMV3enI/AAAAAAAAkN0/z-cZdXeU82AOrI8wiZmYNPfZHHPfXK9lgCLcB/s640/Desctop%2Bscreenshot.png" width="640" /></a></div>
<br />
<br />
Background: We have REST service GET http://host/library which returns the default book name.<br />
now you want new feature you want new API which return something which new feature, you developed this feature but you can not test it on production without restarting :) we created new project <b><i>book1.1</i></b>which has dependency on our existing project which is <b><i>dynamicws</i></b>. we wrote new logic inside new <i style="font-weight: bold;">book1.1 </i>project class BookImpl_1_1 &nbsp;which is same class as BookImpl.<br />
<br />
<div class="p1">
<span class="s1">package</span> com.nilesh.dynamicws;</div>
<div class="p1">
<span class="s1">public</span> <span class="s1">class</span> BookImpl_1_1&nbsp;<span class="s1">implements</span> Book{</div>
<div class="p3" style="text-align: left;">
<span class="s2"><span class="Apple-tab-span"></span></span>&nbsp; &nbsp;@Override</div>
<div class="p1" style="text-align: left;">
<span class="Apple-tab-span"></span><span class="s1">&nbsp; &nbsp; public</span> String getName() {</div>
<div class="p4" style="text-align: left;">
<span class="s2"><span class="Apple-tab-span"></span><span class="Apple-tab-span"></span></span>&nbsp; &nbsp; &nbsp;&nbsp;<span class="s1">return</span><span class="s2"> </span>"I'm dynamic book1"<span class="s2">;</span></div>
<div class="p1" style="text-align: left;">
<span class="Apple-tab-span"></span>&nbsp; &nbsp; }</div>
<div class="p1">
}</div>
<div class="p1">
<br /></div>
<div class="p1">
We build this jar add to the parallel to the jar which is running on staging/production,<br />
http://host/library?jarName=book1.1.jar&amp;className=com.nilesh.dynamicws.BookImpl_1_1</div>
<div class="p1">
and wollah you get new jar response will be :) "I'm dynamic book1" the one which you just developed.<br />
<br />
Finally we created dynamic webservice so can call http://host/library and http://host/library?jarName=book1.1.jar&amp;className=com.nilesh.dynamicws.BookImpl_1_1 and get two different responses.<br />
<br />
Clone&nbsp;<a href="https://github.com/nileshdarade/dynamicws">https://github.com/nileshdarade/dynamicws</a>&nbsp;build/run and enjoy!<br />
<br /></div>
<br />
<br /></div>
