<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contoh Form Bootstrap 5</title>
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH" crossorigin="anonymous">
</head>
<body>
<div class="container mt-5">
    <h2>Kontrol Form di Bootstrap 5</h2>
    <form>
        <!-- Text input -->
        <div class="mb-3">
            <label for="inputText" class="form-label">Nama</label>
            <input type="text" class="form-control" id="inputText" placeholder="Nama Pelanggan">
        </div>
 
       
 
        <!-- Email -->
        <div class="mb-3">
            <label for="inputEmail" class="form-label">Email</label>
            <input type="email" class="form-control" id="inputEmail" placeholder="name@example.com">
        </div>
 
       
 

        <!-- Topik Feedback -->
        <div class="mb-3">
            <label for="selectDropdown" class="form-label">Choose</label>
            <select class="form-select" id="selectDropdown">
                <option selected>Choose...</option>
                <option value="1">option1</option>
                <option value="2">produk2</option>
                <option value="3">Option3</option>
                <option value="3">Option4</option>
                <option value="3">Option5</option>
                <option value="3">Option6</option>
                <option value="3">Option7</option>
                <option value="3">Option8</option>
                <option value="3">Option9</option>
                
            </select>
        </div>
 
      
        <!-- Button -->
        <button type="submit" class="btn btn-primary">Submit</button>
    </form>
</div>
<!-- Bootstrap JavaScript Bundle with Popper -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-YvpcrYf0tY3lHB60NNkmXc5s9fDVZLESaAA55NDzOxhy9GkcIdslK1eN7N6jIeHz" crossorigin="anonymous"></script>
</body>
</html>


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contoh Card Bootstrap 5</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

<div class="container mt-5">

    <h3 class="mb-4">Contoh Card Bootstrap</h3>

    <div class="row g-4">

        <!-- === SEPATU (3 gambar) === -->
        <div class="col-md-4">
            <div class="card shadow-sm h-100">
                <img src="c:\Users\LAB4\Downloads\b92c6a518b766735cf11142761c20870.jpg" class="card-img-top">
                <div class="card-body">
                    <h5 class="card-title">Sonny Angel</h5>
                    <p class="card-text">hiasan.</p>
                    Rp.200.000
                    <a href="#" class="btn btn-primary">Beli</a>
                </div>
            </div>
        </div>

        <div class="col-md-4">
            <div class="card shadow-sm h-100">
                <img src="c:\Users\LAB4\Downloads\4dbb5660d6e598de4d13384e5a3975f7.jpg" class="card-img-top">
                <div class="card-body">
                    <h5 class="card-title">Sonny Angel</h5>
                    <p class="card-text">mainan .</p>
                    Rp.250.000
                    <a href="#" class="btn btn-primary">Beli</a>
                </div>
            </div>
        </div>

        <div class="col-md-4">
            <div class="card shadow-sm h-100">
                <img src="c:\Users\LAB4\Downloads\sonny_angel_songel_sweet_serie_1727829304_18aad88d.jpg" class="card-img-top">
                <div class="card-body">
                    <h5 class="card-title">Sonny Angel</h5>
                    <p class="card-text">bisa untuk gantungan.</p>
                        Rp.300.000
                    <a href="#" class="btn btn-primary">Beli</a>
                </div>
            </div>
        </div>

        <!-- === TAS (3 gambar) === -->
        <div class="col-md-4">
            <div class="card shadow-sm h-100">
                <img src="c:\Users\LAB4\Downloads\825e6115e9c5409f9a7a439b379676c8~tplv-aphluv4xwc-resize-webp_800_800.webp" class="card-img-top">
                <div class="card-body">
                    <h5 class="card-title">Capybara</h5>
                    <p class="card-text">Cocok untuk gantungan tas.</p>
                    Rp.40.000
                    <a href="#" class="btn btn-primary">Beli</a>
                </div>
            </div>
        </div>

        <div class="col-md-4">
            <div class="card shadow-sm h-100">
                <img src="c:\Users\LAB4\Downloads\New-Unisex-Plush-Toy-Cute-Capybara-Figure-capibara-Graduation-Doll-College-Entrance-Examination-Graduation-Gift-Wholesale.avif" class="card-img-top">
                <div class="card-body">
                    <h5 class="card-title">Capybara</h5>
                    <p class="card-text">Desain elegan dan mewah.</p>
                        Rp.140.000
                    
                    <a href="#" class="btn btn-primary">Beli</a>
                </div>
            </div>
        </div>

        <div class="col-md-4">
            <div class="card shadow-sm h-100">
                <img src="c:\Users\LAB4\Downloads\_SIT_CAPYBARA_14_1.webp" class="card-img-top">
                <div class="card-body">
                    <h5 class="card-title">Capybara</h5>
                    <p class="card-text">mainan Lucu dan bisa di gantung ditangan.</p>
                    Rp.170.000
                    <a href="#" class="btn btn-primary">Beli</a>
                </div>
            </div>
        </div>

        <!-- === PARFUM (3 gambar) === -->
        <div class="col-md-4">
            <div class="card shadow-sm h-100">
                <img src="c:\Users\LAB4\Downloads\1f6870b472ba2ea9910db0ef745df40e.jpg_720x720q80.jpg" class="card-img-top">
                <div class="card-body">
                    <h5 class="card-title">Kuromi</h5>
                    <p class="card-text">Warna yang bagus & menarik untuk dijadikan gantungan.</p>
                    400.000
                    <a href="#" class="btn btn-primary">Beli</a>
                </div>
            </div>
        </div>

        <div class="col-md-4">
            <div class="card shadow-sm h-100">
                <img src="c:\Users\LAB4\Downloads\brd-44261_gantungan-kunci-lucu-keychain-karakter-import-warna-pink-sanrioh-kuromih-hello-kittie-melodiy-cinnamorollu-pompourine-animal_full10-1707e330.jpg" class="card-img-top">
                <div class="card-body">
                    <h5 class="card-title">Kuromi</h5>
                    <p class="card-text">Cocok untuk hiasan.</p>
                    200.00
                    <a href="#" class="btn btn-primary">Beli</a>
                </div>
            </div>
        </div>

        <div class="col-md-4">
            <div class="card shadow-sm h-100">
                <img src="c:\Users\LAB4\Downloads\S208617a933b944c095f794f3ba742a4de.jpg_720x720q80.jpg" class="card-img-top">
                <div class="card-body">
                    <h5 class="card-title">Kuromi</h5>
                    <p class="card-text">gantungan/hiasan.</p>
                    300.000
                    <a href="#" class="btn btn-primary">Beli</a>
                </div>
            </div>
        </div>

    </div


    >

<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
