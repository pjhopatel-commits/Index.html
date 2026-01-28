<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Joy | Editor Portfolio</title>

  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      background: #0f0f0f;
      color: #fff;
      overflow-x: hidden;
    }

    header {
      display: flex;
      justify-content: center;
      gap: 20px;
      padding: 20px;
      position: fixed;
      width: 100%;
      top: 0;
      background: rgba(15,15,15,0.8);
      backdrop-filter: blur(10px);
      z-index: 10;
    }

    header button {
      background: transparent;
      border: 1px solid #fff;
      color: #fff;
      padding: 8px 18px;
      border-radius: 20px;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    header button:hover {
      background: #fff;
      color: #000;
      transform: scale(1.05);
    }

    section {
      min-height: 100vh;
      padding: 120px 10%;
      display: none;
      animation: fadeSlide 0.6s ease;
    }

    section.active {
      display: block;
    }

    @keyframes fadeSlide {
      from {
        opacity: 0;
        transform: translate
