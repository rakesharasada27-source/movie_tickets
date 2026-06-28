<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cinema Ticket Booking</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:#0f172a;
    color:white;
    min-height:100vh;
}

.container{
    width:95%;
    max-width:1400px;
    margin:auto;
    padding:30px;
}

/* Hero Banner */

.hero{
    height:300px;
    border-radius:25px;
    overflow:hidden;
    position:relative;
    margin-bottom:40px;
}

.hero img{
    width:100%;
    height:100%;
    object-fit:cover;
}

.hero::before{
    content:"";
    position:absolute;
    inset:0;
    background:linear-gradient(
        to top,
        rgba(0,0,0,.95),
        rgba(0,0,0,.2)
    );
}

.movie-info{
    position:absolute;
    left:30px;
    bottom:30px;
}

.movie-info h1{
    font-size:40px;
}

.movie-info p{
    color:#cbd5e1;
}

/* Main Layout */

.booking-layout{
    display:grid;
    grid-template-columns:2fr 1fr;
    gap:30px;
}

/* Seat Section */

.seat-section{
    background:#111827;
    border-radius:20px;
    padding:30px;
}

.screen-label{
    text-align:center;
    color:#94a3b8;
    margin-bottom:10px;
}

.screen{
    width:80%;
    height:90px;
    margin:auto;
    background:white;
    border-radius:100% / 50%;
    transform:perspective(500px) rotateX(-40deg);
    box-shadow:
        0 0 30px white,
        0 0 80px rgba(255,255,255,.6);
}

.seat-map{
    margin-top:60px;
}

.row{
    display:flex;
    justify-content:center;
    align-items:center;
    gap:8px;
    margin-bottom:12px;
}

.row-label{
    width:25px;
    color:#94a3b8;
}

.seat{
    width:35px;
    height:35px;
    border-radius:10px 10px 4px 4px;
    background:#334155;
    cursor:pointer;
    transition:.3s;
}

.seat:hover{
    transform:translateY(-5px);
    background:#3b82f6;
}

.selected{
    background:#22c55e !important;
    box-shadow:0 0 12px #22c55e;
}

.booked{
    background:#ef4444 !important;
    cursor:not-allowed;
}

.legend{
    display:flex;
    justify-content:center;
    gap:30px;
    margin-top:30px;
}

.legend-item{
    display:flex;
    align-items:center;
    gap:8px;
}

.legend-box{
    width:18px;
    height:18px;
    border-radius:4px;
}

/* Summary Card */

.summary{
    background:#111827;
    border-radius:20px;
    padding:25px;
    height:fit-content;
    position:sticky;
    top:20px;
}

.summary h2{
    margin-bottom:20px;
}

.card{
    background:#1e293b;
    border-radius:15px;
    padding:15px;
    margin-bottom:15px;
}

.summary-row{
    display:flex;
    justify-content:space-between;
    margin:12px 0;
}

.selected-seats{
    min-height:60px;
    color:#60a5fa;
}

.total{
    font-size:28px;
    font-weight:bold;
    color:#22c55e;
}

button{
    width:100%;
    padding:15px;
    border:none;
    border-radius:12px;
    background:#2563eb;
    color:white;
    font-size:16px;
    cursor:pointer;
    transition:.3s;
}

button:hover{
    background:#1d4ed8;
}

@media(max-width:900px){

    .booking-layout{
        grid-template-columns:1fr;
    }

    .summary{
        position:relative;
    }

    .seat{
        width:28px;
        height:28px;
    }

    .movie-info h1{
        font-size:28px;
    }
}

</style>
</head>
<body>

<div class="container">

    <div class="hero">
        <img src="https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?w=1600" alt="">
        <div class="movie-info">
            <h1>Avengers: Endgame</h1>
            <p>Action • Adventure • 3h 1m</p>
        </div>
    </div>

    <div class="booking-layout">

        <!-- Seat Area -->

        <div class="seat-section">

            <div class="screen-label">
                ALL EYES THIS WAY PLEASE
            </div>

            <div class="screen"></div>

            <div class="seat-map" id="seatMap"></div>

            <div class="legend">

                <div class="legend-item">
                    <div class="legend-box" style="background:#334155"></div>
                    Available
                </div>

                <div class="legend-item">
                    <div class="legend-box" style="background:#22c55e"></div>
                    Selected
                </div>

                <div class="legend-item">
                    <div class="legend-box" style="background:#ef4444"></div>
                    Booked
                </div>

            </div>

        </div>

        <!-- Summary -->

        <div class="summary">

            <h2>Booking Summary</h2>

            <div class="card">

                <div class="summary-row">
                    <span>Movie</span>
                    <span>Endgame</span>
                </div>

                <div class="summary-row">
                    <span>Date</span>
                    <span>24 Jun</span>
                </div>

                <div class="summary-row">
                    <span>Time</span>
                    <span>7:30 PM</span>
                </div>

            </div>

            <div class="card">

                <h3>Selected Seats</h3>

                <div class="selected-seats" id="seatList">
                    No seats selected
                </div>

            </div>

            <div class="card">

                <div class="summary-row">
                    <span>Tickets</span>
                    <span id="ticketCount">0</span>
                </div>

                <div class="summary-row">
                    <span>Total</span>
                    <span class="total">₹<span id="total">0</span></span>
                </div>

            </div>

            <button onclick="confirmBooking()">
                Confirm Booking
            </button>

        </div>

    </div>

</div>

<script>

const seatMap = document.getElementById("seatMap");

const rows = ["A","B","C","D","E","F","G","H","I","J"];
const seatsPerRow = 12;
const pricePerSeat = 250;

let selectedSeats = [];

rows.forEach(rowLetter=>{

    const row = document.createElement("div");
    row.className = "row";

    const label = document.createElement("div");
    label.className = "row-label";
    label.innerText = rowLetter;

    row.appendChild(label);

    for(let i=1;i<=seatsPerRow;i++){

        const seat = document.createElement("div");
        seat.className = "seat";

        const seatNumber = rowLetter+i;

        if(Math.random()<0.12){
            seat.classList.add("booked");
        }

        seat.addEventListener("click",()=>{

            if(seat.classList.contains("booked"))
                return;

            if(seat.classList.contains("selected")){

                seat.classList.remove("selected");

                selectedSeats =
                    selectedSeats.filter(
                        s=>s!==seatNumber
                    );

            }else{

                seat.classList.add("selected");

                selectedSeats.push(seatNumber);
            }

            updateSummary();
        });

        row.appendChild(seat);
    }

    seatMap.appendChild(row);
});

function updateSummary(){

    const seatList =
        document.getElementById("seatList");

    const ticketCount =
        document.getElementById("ticketCount");

    const total =
        document.getElementById("total");

    if(selectedSeats.length===0){

        seatList.innerHTML =
            "No seats selected";

    }else{

        seatList.innerHTML =
            selectedSeats.join(", ");
    }

    ticketCount.innerHTML =
        selectedSeats.length;

    total.innerHTML =
        selectedSeats.length * pricePerSeat;
}

function confirmBooking(){

    if(selectedSeats.length===0){

        alert("Please select at least one seat.");
        return;
    }

    alert(
        `Booking Confirmed!\n\nSeats: ${selectedSeats.join(", ")}\nTotal: ₹${selectedSeats.length * pricePerSeat}`
    );
}

</script>

</body>
</html>
<div class="card">

    <h3>Payment Method</h3>

    <div class="payment-option">
        <input type="radio" id="upi" name="payment" value="UPI" checked>
        <label for="upi">📱 UPI</label>
    </div>

    <div class="payment-option">
        <input type="radio" id="card" name="payment" value="Credit/Debit Card">
        <label for="card">💳 Credit / Debit Card</label>
    </div>

    <div class="payment-option">
        <input type="radio" id="netbanking" name="payment" value="Net Banking">
        <label for="netbanking">🏦 Net Banking</label>
    </div>

    <div class="payment-option">
        <input type="radio" id="wallet" name="payment" value="Wallet">
        <label for="wallet">👛 Wallet</label>
    </div>

</div>

<button onclick="confirmBooking()">
    Pay & Book Ticket
</button>
