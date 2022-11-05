
![images](https://user-images.githubusercontent.com/117507840/200123231-d196c981-f8da-4bab-ac9b-d9fe898dc2c9.jpeg)
Welcome to the RootMachina34 wiki!
# selam kodseverler bu benim ilk yazım 
Html kodları ile Şifre üreticisi yapımı kodları

Eğer bir hata ile karşılaşırsanız bana bildirebilirsiniz


<!DOCTYPE html>
<html lang="TR-tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JavaScript Rastgele Şifre Üretme (Şifre Üretici) - Divebi.com</title>
</head>
<body>
  <input id="pswBox" type="text">
  <input type="button" value="Şifre Üret" onclick="randomPsw('8','pswBox');">
  <script>
    function randomPsw(len , rnd) {
    var character = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890!@#$%&*()";
    var lengthPsw = len;
    var randomPsw = '';
    for (var i=0; i < lengthPsw; i++) {
      var numPws = Math.floor(Math.random() * character.length);
      randomPsw += character.substring(numPws,numPws+1);
    }
    document.getElementById(rnd).value = randomPsw;
    }
  </script>
</body>
</html>