# SyntaxBigQuerybyLisa
-- Membuat tabel analisa dengan menggabungkan 4 tabel (kf_final_transaction, kf_inventory, kf_kantor_cabang, kf_product)
CREATE OR REPLACE TABLE `rakamin-kf-analytics-488507.kimia_farma.analisa_table` AS
SELECT 
    ft.transaction_id,
    ft.date,
    ft.branch_id,
    kc.branch_name,
    kc.kota,
    kc.provinsi,
    kc.rating AS rating_cabang,
    ft.customer_name,
    ft.product_id,
    p.product_name,
    p.price AS actual_price,
    ft.discount_percentage,
    -- Menentukan persentase gross laba berdasarkan ketentuan harga
    CASE 
        WHEN p.price <= 50000 THEN 0.10
        WHEN p.price > 50000 AND p.price <= 100000 THEN 0.15
        WHEN p.price > 100000 AND p.price <= 300000 THEN 0.20
        WHEN p.price > 300000 AND p.price <= 500000 THEN 0.25
        WHEN p.price > 500000 THEN 0.30
    END AS persentase_gross_laba,
    -- Menghitung nett sales (harga setelah diskon)
    p.price * (1 - ft.discount_percentage/100) AS nett_sales,
    -- Menghitung nett profit (keuntungan setelah diskon dan laba)
    (p.price * (1 - ft.discount_percentage/100)) * 
    CASE 
        WHEN p.price <= 50000 THEN 0.10
        WHEN p.price > 50000 AND p.price <= 100000 THEN 0.15
        WHEN p.price > 100000 AND p.price <= 300000 THEN 0.20
        WHEN p.price > 300000 AND p.price <= 500000 THEN 0.25
        WHEN p.price > 500000 THEN 0.30
    END AS nett_profit,
    ft.rating AS rating_transaksi
FROM 
    `rakamin-kf-analytics-488507.kimia_farma.kf_final_transaction` ft
LEFT JOIN 
    `rakamin-kf-analytics-488507.kimia_farma.kf_inventory` inv ON ft.product_id = inv.product_id AND ft.branch_id = inv.branch_id
LEFT JOIN 
    `rakamin-kf-analytics-488507.kimia_farma.kf_kantor_cabang` kc ON ft.branch_id = kc.branch_id
LEFT JOIN 
    `rakamin-kf-analytics-488507.kimia_farma.kf_product` p ON ft.product_id = p.product_id;
