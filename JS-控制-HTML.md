reprint：http://www.html5rocks.com/en/tutorials/file/dndfiles/

      output.push('<li><strong>', escape(f.name), '</strong> (', f.type || 'n/a', ') - ',
                  f.size, ' bytes, last modified: ',
                  f.lastModifiedDate ? f.lastModifiedDate.toLocaleDateString() : 'n/a',
                  '</li>');      

         var span = document.createElement('span');
         span.innerHTML = ['<img class="thumb" src="', e.target.result,'"title="',escape(photofile.name), '"/>'].join('');

JS 控制 HTML.



***
JS 控制时间.

 /*
		  var myTime = ""+mydate.getFullYear();
		  
		  if(mydate.getMonth > 9 )
		    myTime+=""+(mydate.getMonth()+1);
		  else
		    myTime+="0"+(mydate.getMonth()+1);
	      if(mydate.getDate>10)
		  myTime += ""+mydate.getDate();
		  else
		  myTime += "0"+mydate.getDate();
		  
		  if(mydate.getHours()>10)
		  myTime += ""+mydate.getHours();
		  else
		  myTime += "0"+mydate.getHours();
		  
		  if(mydate.getMinutes()>10)
		  myTime += ""+mydate.getMinutes();
		  else
		  myTime += "0"+mydate.getMinutes();
		  
		  if(mydate.getSeconds()>10)
		  myTime += ""+mydate.getSeconds();
		  else
		  myTime += "0"+mydate.getSeconds();
		  
		  myTime = 100000000000000 - mydate.getTime();
		  
		  console.log(myTime);*/
//		  var imgs = $("#editor img");  //获取文本域中的图片标签
		  //var srcs = new Array();
//		  var srcs = new Array();
//		  var imgString;
//		  var index = 0;
		  /*
		  for(i = 0; i<imgs.length;i++){
			imgString = imgs[i];
		    console.log(imgs[i].src);
		  }*/
//		  imgs.each(function(){   //获取文本域中的图片标签明细
	//	    console.log("ForEach",$(this).context.src); 
//			srcs.push($(this).context.src);
//		  });
	//		console.log(srcs);
	//		console.log("array+++",$.fn.uploadImgs);
//			var postImgs = $.fn.uploadImgs;               //获取插入图片数据
//			var postImgs = $.fn.uploadImgs;               //获取插入图片数据
//			console.log("postImgs", postImgs);

