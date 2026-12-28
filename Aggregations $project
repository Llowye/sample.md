// 1
db.buku.aggregate([{ $project: { judul: 1 } }])
// 2
db.buku.aggregate([{ $project: { _id: 0, judul: 1 } }])
// 3
db.buku.aggregate([{ $project: { penulis: 0 } }])
// 4
db.buku.aggregate([{ $project: { nama_buku: "$judul" } }])
// 5
db.buku.aggregate([{ $project: { judul: 1, tahun: 1 } }])
