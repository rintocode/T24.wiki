# 1. Untuk Compaile docker :
	 Buka: https://labs.play-with-docker.com/# 
	 Login dulu dan docker : login menggunakan google
	 Ketik : docker pull zumasys/jbase
	 Ketik : docker run -it -d --name=server zumasys/jbase
	 Ketik : docker exec -it server bash
	 Ketik : jsh “untuk masuk ke jsh”
# 2. Cara membuat program :
	 CREATE.FILE (NAMA FOLDER) TYPE=UD Contoh : CREATE.FILE MOBILE.BP TYPE=UD 
	 JED (NAMA FOLDER) (NAMA FILE) Contoh : JED MOBILE.BP VALIDASI.EMAIL (Menambahkan/membuat file baru atau mengedit file baru) 
	 Catatan dalam pembuatan program :
		1. Awali dengan : PROGRAM (NAMA FILE) "PEMBUKA"
		2. Akhiri dengan : END "PENUTUP" 
	 Melakukan save dengan cara : Klik ESC -> FI
	 BASIC (NAMA FOLDER) (NAMA FILE) BASIC MOBILE.BP VALIDASI.EMAIL "UNTUK MELAKUKAN COMPAILE"
	 RUN (NAMA FOLDER) (NAMA FILE) CONTOHNYA : RUN MOBILE.BP VALIDASI.EMAIL "MELAKUKAN RUN"

