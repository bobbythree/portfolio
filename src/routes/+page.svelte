<script>
  import Heading from "#lib/components/heading.svelte";
  import SubHeading from "#lib/components/subHeading.svelte";

  import { onMount } from "svelte";
  let canvas;

  onMount(() => {
    const ctx = canvas.getContext("2d");
    canvas.width = 600;
    canvas.height = 600;

    //flower variables
    let number = 0;
    let scale = 10;

    function drawFlower() {
      ctx.globalCompositeOperation = "destination-over";
      let angle = number * 5;
      let radius = scale * Math.sqrt(number);
      let posX = radius * Math.sin(angle) + canvas.width / 2;
      let posY = radius * Math.cos(angle) + canvas.height / 2;

      ctx.fillStyle = "black";
      ctx.strokeStyle = "steelblue";
      ctx.lineWidth = 4;
      ctx.beginPath();
      ctx.arc(posX, posY, number, 0, Math.PI * 2);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      number++;
    }

    function animateFlower() {
      drawFlower();
      if (number > 110) return;
      requestAnimationFrame(animateFlower);
    }
    animateFlower();
  });
</script>

<div id="heading-div">
  <Heading heading={"Robert Edward Lewis III"} />
  <SubHeading subHeading={"Web Dev | Linux Enthusiast"} />
</div>

<div id="main-container">
  <div id="flower-container">
    <canvas bind:this={canvas}></canvas>
  </div>
  <div id="bio-container">
    <div id="bio">
      <div id="p-div">
        <p>
          <span class="bio-heading">ABOUT ME:</span>
          <br />
          I’m a full-stack software engineer who builds web applications for businesses
          that have outgrown the tools available to them. When existing platforms
          only solve part of the problem—or force a team into workarounds, duplicated
          effort, and disconnected systems—I design software around the business
          itself: its processes, priorities, people, and future direction.
        </p>
        <p>
          <span class="bio-heading">WHAT I BUILD:</span>
          <br />
          <span>•</span> Custom business management platforms
          <br />
          <span>•</span> Internal dashboards and administrative tools
          <br />
          <span>•</span> REST APIs and backend services
          <br />
          <span>•</span> Client portals and authentication systems
          <br />
          <span>•</span> Linux-based deployment and cloud infrastructure
          <br />
          <span>•</span> Automation and workflow tools
        </p>
        <p>
          <span class="bio-heading">HOW I WORK:</span>
          <br />
          <span>•</span>
          <br />
          <span>•</span>
          <br />
          <span>•</span>
          <br />
          <span>•</span>
          <br />
          <span>•</span>
          <br />
          <span>•</span>
        </p>
      </div>
    </div>
  </div>
</div>

<style>
  #heading-div {
    padding-left: 15vw;
  }

  #main-container {
    padding-left: 15vw;
    display: flex;
  }

  #flower-container {
    margin-top: 8rem;
    width: 50vw;
  }

  .bio-heading {
    color: hsl(123, 33%, 65%);
  }

  #bio-container {
    margin-top: 8rem;
    margin-right: 5rem;
    margin-left: 5rem;
    max-width: 100%;
  }

  #bio {
    margin: 4rem 4rem;
    padding-left: 1rem;
    color: hsl(207, 33%, 55%);
    max-width: 100%;
  }

  p {
    padding: 2rem;
    border-width: 1px;
    border-radius: 5px;
  }

  span {
    color: hsl(34, 50%, 88%);
  }

  @media screen and (max-width: 1368px) {
    #bio-container {
      margin-left: 0;
    }
  }

  @media screen and (max-width: 1260px) {
    #main-container {
      padding: 0;
      flex-direction: column;
      align-items: center;
    }
    #flower-container {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    #bio-container {
      margin-top: 0;
      margin-left: 5rem;
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    #bio {
      width: 100%;
      margin: 3rem;
      padding: 0;
      width: 75vw;
    }
  }

  @media screen and (max-width: 800px) {
    #heading-div {
      padding: 0;
    }
    #main-container {
      padding: 0;
    }
  }

  @media screen and (max-width: 666px) {
    #flower-container {
      margin-top: 3rem;
    }
    canvas {
      width: 75vw;
    }
    #bio-container {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    #bio {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
    }
  }
</style>
