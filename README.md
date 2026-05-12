## How much data your publisher program will send to the message broker in one run?    
Di `main.rs`, terlihat fungsi `publish_event()` dilakukan sebanyak 5 kali. Artinya, Publisher akan mengrimkan 5 event/data ke message broker dalam satu kali run program.    
Semua data ini dikirim ke antrean yang sama, yaitu `user_created`. Karena program ini bersifat sekuensial (berurutan), kelima pesan tersebut akan masuk ke antrean RabbitMQ hampir secara bersamaan.
  
## The url of: `amqp://guest:guest@localhost:5672` is the same as in the subscriber program, what does it mean?   
`amqp://guest:guest@localhost:5672` milik publisher sama dengan milik subscriber agar mereka bisa berkomunikasi di titik temu yang sama, sehingga publisher bisa mengirim event ke subscriber dengan tepat sasaran dan di saat yang bersamaan subscriber bisa memantau event yang ia tunggu di tempat yang tepat sasaran juga.