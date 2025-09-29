<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Liz — un espacio para los dos</title>
  <style>
    html,body{height:100%;margin:0;background:#000;overflow:hidden;font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial}
    .stage{position:relative;width:100%;height:100%;display:flex;align-items:center;justify-content:center}
    #three-canvas{width:100%;height:100%;display:block}

    .label{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);z-index:5;text-align:center;pointer-events:none;}
    .label h1{margin:0;font-size:6vmin;letter-spacing:8px;color:#fff;text-transform:uppercase;text-shadow:0 0 40px rgba(180,120,255,0.5),0 0 80px rgba(100,200,255,0.4);font-weight:800;}
    .label h2{margin-top:8px;margin-bottom:0;font-weight:600;font-size:3vmin;color:#ffd6ea;opacity:0.9}

    .floating {position:absolute;inset:0;pointer-events:none;z-index:6;overflow:hidden;}
    .floating span{position:absolute;white-space:nowrap;font-weight:700;font-size:2.4vmin;user-select:none;animation-name:floatUp;animation-timing-function:linear;animation-iteration-count:infinite;opacity:0.95;transform-origin:center;text-shadow:0 0 8px rgba(255,255,255,0.08),0 0 20px rgba(160,200,255,0.2);color:#fff}
    @keyframes floatUp{0%{transform:translateY(110vh) scale(0.6) rotate(0deg);opacity:0}8%{opacity:1}100%{transform:translateY(-30vh) scale(1) rotate(360deg);opacity:0}}

    .click-spark{position:absolute;width:14px;height:14px;border-radius:50%;pointer-events:none;mix-blend-mode:screen;filter:blur(6px)}

    .holo-overlay{position:absolute;inset:0;z-index:4;pointer-events:none;mix-blend-mode:screen}
    .holo-overlay:before{content:"";position:absolute;left:-30%;top:40%;width:160%;height:60%;background:linear-gradient(90deg,transparent 0%, rgba(200,200,255,0.06) 45%, rgba(255,255,255,0.18) 50%, rgba(200,200,255,0.06) 55%, transparent 100%);transform:rotate(-14deg);animation:scan 4s linear infinite}
    @keyframes scan{0%{transform:translateX(-100%) rotate(-14deg)}100%{transform:translateX(100%) rotate(-14deg)}}

    .pulse{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:42vmin;height:42vmin;border-radius:50%;filter:blur(50px);z-index:2;opacity:0.12;pointer-events:none;background:radial-gradient(circle at 30% 30%, rgba(200,150,255,0.9), transparent 30%), radial-gradient(circle at 70% 70%, rgba(120,200,255,0.9), transparent 30%);animation:pulse 3s ease-in-out infinite}
    @keyframes pulse{0%{transform:translate(-50%,-50%) scale(0.9)}50%{transform:translate(-50%,-50%) scale(1.08)}100%{transform:translate(-50%,-50%) scale(0.9)}}

    /* fondo galáctico con estrellas */
    .stars{position:absolute;inset:0;z-index:1;background:radial-gradient(ellipse at bottom, #0d1b2a 0%, #000 100%);overflow:hidden}
    .star{position:absolute;width:2px;height:2px;background:#fff;border-radius:50%;opacity:0.8;animation:twinkle 3s infinite}
    @keyframes twinkle{0%,100%{opacity:0.2;transform:scale(1)}50%{opacity:1;transform:scale(1.5)}}

    @media (max-width:600px){.label h1{font-size:9vmin}.floating span{font-size:3.8vmin}}
  </style>
</head>
<body>
  <div class="stage">
    <div class="stars" id="stars"></div>
    <canvas id="three-canvas"></canvas>

    <div class="pulse" aria-hidden="true"></div>
    <div class="holo-overlay" aria-hidden="true"></div>

    <div class="label">
      <h1>Liz</h1>
      <h2>you are my only love</h2>
    </div>

    <div class="floating" id="floating"></div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.min.js"></script>
  <script>
    const canvas = document.getElementById('three-canvas');
    const renderer = new THREE.WebGLRenderer({canvas, alpha:true, antialias:true});
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.setClearColor(0x000000, 0);
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(40, 2, 0.1, 1000);
    camera.position.set(0,0,60);

    const light = new THREE.PointLight(0xaa66ff, 1.2, 300);
    light.position.set(50,50,70);
    scene.add(light);
    const light2 = new THREE.PointLight(0x66ddff, 1, 300);
    light2.position.set(-40,-20,30);
    scene.add(light2);

    function createHeartShape(scale=1){
      const shape = new THREE.Shape();
      const points = [];
      for(let t=0;t<=Math.PI*2; t+=0.02){
        const x = 16*Math.pow(Math.sin(t),3);
        const y = 13*Math.cos(t)-5*Math.cos(2*t)-2*Math.cos(3*t)-Math.cos(4*t);
        points.push(new THREE.Vector2(x*0.6*scale, y*0.6*scale));
      }
      shape.moveTo(points[0].x, points[0].y);
      for(let i=1;i<points.length;i++) shape.lineTo(points[i].x, points[i].y);
      return shape;
    }
    const heartShape = createHeartShape(1.8);
    const extrudeSettings = {depth:6, bevelEnabled:true, bevelSegments:6, steps:2, bevelSize:1.8, bevelThickness:1.2};
    const geometry = new THREE.ExtrudeGeometry(heartShape, extrudeSettings);
    geometry.center();

    const material = new THREE.MeshPhysicalMaterial({color:0xcc66ff, metalness:0.3, roughness:0.1, transmission:0.5, opacity:0.95, transparent:true, emissive:0xaa66ff, emissiveIntensity:0.9, clearcoat:0.6});
    const heart = new THREE.Mesh(geometry, material);
    heart.scale.set(0.9,0.9,0.9);
    scene.add(heart);

    const geoEdges = new THREE.EdgesGeometry(geometry);
    const matLine = new THREE.LineBasicMaterial({color:0x99e0ff, linewidth:1, transparent:true, opacity:0.9});
    const wire = new THREE.LineSegments(geoEdges, matLine);
    wire.scale.set(1.002,1.002,1.002);
    scene.add(wire);

    const layers = new THREE.Group();
    for(let i=0;i<6;i++){
      const g = geometry.clone();
      const m = new THREE.MeshPhysicalMaterial({color:0xbb99ff, transmission:0.6, opacity:0.15, transparent:true, roughness:0.2, metalness:0.1});
      const mesh = new THREE.Mesh(g,m);
      mesh.scale.set(1 - i*0.02,1 - i*0.02,1);
      mesh.position.z = -i*0.6;
      layers.add(mesh);
    }
    scene.add(layers);

    function resize(){
      const w = window.innerWidth;
      const h = window.innerHeight;
      renderer.setSize(w,h);
      camera.aspect = w/h;
      camera.updateProjectionMatrix();
    }
    window.addEventListener('resize', resize);
    resize();

    function animate(t){
      const time = t*0.001;
      heart.rotation.y = Math.sin(time*0.6)*0.25;
      heart.rotation.x = Math.sin(time*0.4)*0.12;
      wire.rotation.copy(heart.rotation);
      layers.rotation.y = heart.rotation.y*0.9;
      const s = 0.95 + 0.06*Math.sin(time*2.8);
      heart.scale.set(s,s,s);
      renderer.render(scene,camera);
      requestAnimationFrame(animate);
    }
    requestAnimationFrame(animate);

    const words = ["I love you","❤ I love you","Te amo","Mi galaxia","Para siempre","I love You"];
    const floating = document.getElementById('floating');
    function addFloating(){
      const span = document.createElement('span');
      span.textContent = words[Math.floor(Math.random()*words.length)];
      const size = 12 + Math.random()*20;
      span.style.fontSize = size + 'px';
      span.style.left = Math.random()*100 + 'vw';
      const duration = 7 + Math.random()*8;
      span.style.animationDuration = duration + 's';
      floating.appendChild(span);
      setTimeout(()=>{span.remove();}, (duration+0.3)*1000);
    }
    setInterval(addFloating, 700);

    document.addEventListener('pointerdown', (e)=>{
      const spark = document.createElement('div');
      spark.className = 'click-spark';
      spark.style.left = (e.clientX-7) + 'px';
      spark.style.top  = (e.clientY-7) + 'px';
      spark.style.background = 'radial-gradient(circle, rgba(200,180,255,1) 0%, rgba(100,200,255,0.8) 40%, transparent 70%)';
      document.body.appendChild(spark);
      setTimeout(()=>{spark.style.transition='opacity 600ms'; spark.style.opacity=0;},40);
      setTimeout(()=>spark.remove(),800);
    });

    // estrellas dinámicas
    const starContainer = document.getElementById('stars');
    for(let i=0;i<120;i++){
      const s = document.createElement('div');
      s.className='star';
      s.style.top = Math.random()*100 + '%';
      s.style.left = Math.random()*100 + '%';
      s.style.animationDuration = (2+Math.random()*4)+'s';
      starContainer.appendChild(s);
    }

    document.addEventListener('touchmove', (e)=>{e.preventDefault();}, {passive:false});
  </script>
</body>
</html>
