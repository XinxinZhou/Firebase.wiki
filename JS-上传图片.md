* <script>
*  document.getElementById("photo-upload").addEventListener('change',handleFileSelect,false);
*  var headicons = [];
*         
*         function handleFileSelect(evt) {
*           var fs = evt.target.files; 
*             console.log(fs);

*           for (var i = 0, f; f = fs[i]; i++) {     
*                var reader = new FileReader();
*                reader.onload = (function(photofile){
*                  return function(e) {
*                    var span = document.createElement('span');
*                    span.innerHTML = ['<img class="thumb" src="', e.target.result,
*                                     '" title="', escape(photofile.name), '"/>'].join('');
*                    document.getElementById('photolist').insertBefore(span,null);
*                    headicons.push(e.target.result);  
*                 };   
*                })(f);
*               reader.readAsDataURL(f);
*             }
*             console.log("headicons",headicons);  
*         };
* </script>

* <input type="file" accept="image/*" capture="camera" id="photo-upload" multiple>

