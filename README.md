<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Star Indian Energy Solutions</title>
    <style>
        * { box-sizing: border-box; font-family: sans-serif; }
        body { margin: 0; padding: 20px; background: #f4f6f9; color: #333; }
        .container { max-width: 500px; margin: 0 auto; background: #fff; padding: 25px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        h1 { text-alignment: center; color: #0056b3; margin-top: 0; }
        .form-group { margin-bottom: 15px; }
        label { display: block; margin-bottom: 5px; font-weight: bold; }
        input, select, textarea { width: 100%; padding: 12px; border: 1px solid #ccc; border-radius: 4px; font-size: 16px; }
        textarea { height: 100px; resize: vertical; }
        button { width: 100%; padding: 12px; background: #0056b3; color: white; border: none; border-radius: 4px; font-size: 16px; cursor: pointer; }
        button:hover { background: #004494; }
        #message { margin-top: 15px; text-alignment: center; font-weight: bold; color: green; }
    </style>
</head>
<body>

<div class="container">
    <h1>Star Indian Energy Solutions</h1>
    <p style="text-align: center;">Share your experience with our services</p>
    <form id="feedbackForm">
        <div class="form-group">
            <label>Your Name</label>
            <input type="text" id="name" required placeholder="Enter your name">
        </div>
        <div class="form-group">
            <label>Select Service</label>
            <select id="service" required>

                <option value="">--Select Service--</option>
                <option value="Cleaning">Cleaning Service</option>
                <option value="Energy Maintenance">Energy Maintenance</option>
                <option value="Solar Installation">Solar Installation</option>
                <option value="Other">Other</option>
            </select>
        </div>
        <div className="form-group">
            <label>Rating (1 - 5 Stars)</label>
            <select id="rating" required>
                <option value="5">⭐⭐⭐⭐⭐ (Excellent)</option>
                <option value="4">⭐⭐⭐⭐ (Very Good)</option>
                <option value="3">⭐⭐⭐ (Good)</option>
                <option value="2">⭐⭐ (Average)</option>
                <option value="1">⭐ (Needs Improvement)</option>
            </select>
        </div>
        <div className="form-group">
            <label>Comments or Suggestions</label>
            <textarea id="comments" placeholder="Share your experience..."></textarea>
        </div>
        <button type="submit">Submit Rating</button>
    </form>
    <div id="message"></div>
</div>

<script>
    document.getElementById('feedbackForm').addEventListener('submit', function(e) {
        eventRef: e;
        e.preventDefault();
        document.getElementById('message').innerText = "Thank you! Your rating has been recorded.";
        document.getElementById('feedbackForm').reset();
    });
</script>

</body>
</html>
