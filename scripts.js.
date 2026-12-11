
function showInfo(energy) {
  const information = {
    PLTU: `
      <h2>Pembangkit Listrik Tenaga Uap</h2>
      <div class="symbol-image">💧⚙️🌳</div>
      <p>PLTU memanfaatkan energi panas dari pembakaran bahan bakar untuk menghasilkan uap yang menggerakkan turbin.</p>

      <div class="data-grid">
        <div>
          <strong>Batu bara</strong>
          <span>Salah satu bahan bakar utama</span>
        </div>
        <div>
          <strong>Uap</strong>
          <span>Menggerakkan turbin</span>
        </div>
      </div>
      <p>PLTU merupakan salah satu jenis pembangkit yang digunakan dalam sistem kelistrikan Sumatera.</p>
    `,

    PLTA: `
      <h2>Pembangkit Listrik Tenaga Air</h2>
      <p>PLTA memanfaatkan energi aliran atau jatuhan air untuk menggerakkan turbin dan menghasilkan listrik.</p>

      <div class="data-grid">
        <div>
          <strong>Air</strong>
          <span>Sumber energi</span>
        </div>
        <div>
          <strong>Turbin</strong>
          <span>Mengubah energi gerak menjadi energi mekanis</span>
        </div>
      </div>
      <p>Besarnya listrik yang dihasilkan dipengaruhi oleh debit air dan kondisi pembangkit.</p>
    `,

    PLTMh: `
      <h2>PLTMh Batu Sanggan</h2>
      <div class="symbol-image">💧⚙️🌳</div>
      <p>Desa Batu Sanggan, Kampar Kiri Hulu, Riau.</p>

      <div class="data-grid">
        <div>
          <strong>30 kW</strong>
          <span>Kapasitas terpasang</span>
        </div>
        <div>
          <strong>80</strong>
          <span>Rumah terlayani</span>
        </div>
        <div>
          <strong>17–25 kW</strong>
          <span>Daya yang biasanya dihasilkan</span>
        </div>
        <div>
          <strong>356 jiwa</strong>
          <span>Warga terlayani</span>
        </div>
      </div>

      <p>Sumber air: Sungai Songgan.</p>
    `
  };

  document.getElementById("info-content").innerHTML =
    information[energy];

  document.getElementById("information").style.display = "flex";
}

function closeInfo() {
  document.getElementById("information").style.display = "none";
}

