// 1
db.buku.aggregate([{ $group: { _id: "$tahun" } }])
// 2
db.buku.aggregate([{ $group: { _id: "$tahun", total: { $sum: 1 } } }])
// 3
db.buku.aggregate([{ $group: { _id: null, total: { $sum: "$jumlah" } } }])
// 4
db.buku.aggregate([{ $group: { _id: "$tahun", rata: { $avg: "$jumlah" } } }])
// 5
db.buku.aggregate([{ $group: { _id: "$tahun", terbanyak: { $max: "$jumlah" } } }])
