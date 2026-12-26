<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">

<title>3Dスーパーマーケット</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    touch-action: none;
}

body {
    overflow: hidden;
    background: #b9d8ee;
    font-family: sans-serif;
}

#game {
    width: 100vw;
    height: 100dvh;
}

#ui {
    position: fixed;
    inset: 0;
    pointer-events: none;
    color: white;
}

#title {
    position: absolute;
    top: 10px;
    left: 10px;
    background: #333333bb;
    padding: 10px;
    border-radius: 10px;
    font-size: 12px;
    line-height: 1.6;
}

#hint {
    position: absolute;
    top: 10px;
    right: 10px;
    background: #333333bb;
    padding: 10px;
    border-radius: 10px;
    font-size: 11px;
}

#joystick {
    position: absolute;
    left: 20px;
    bottom: 25px;
    width: 120px;
    height: 120px;
    border-radius: 50%;
    background: #ffffff35;
    border: 2px solid #ffffff90;
    pointer-events: auto;
}

#stick {
    position: absolute;
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: #ffffffcc;
    left: 33px;
    top: 33px;
}

#look {
    position: absolute;
    right: 0;
    bottom: 0;
    width: 60%;
    height: 75%;
    pointer-events: auto;
}
</style>
</head>

<body>

<div id="game"></div>

<div id="ui">

    <div id="title">
        🏪 スーパー内装制作<br>
        📏 横：6m<br>
        📏 奥行：9m<br>
        📏 高さ：3m<br>
        🚪 入口：幅2m<br>
        🏘️ 外：住宅街
    </div>

    <div id="hint">
        左：移動<br>
        右：視点変更
    </div>

    <div id="joystick">
        <div id="stick"></div>
    </div>

    <div id="look"></div>

</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<script>

// ==================================
// 1. 基本設定
// ==================================

const scene = new THREE.Scene();

scene.background = new THREE.Color(0x9bcaf0);

scene.fog = new THREE.Fog(0x9bcaf0, 35, 100);

const camera = new THREE.PerspectiveCamera(
    75,
    window.innerWidth / window.innerHeight,
    0.1,
    150
);

camera.position.set(0, 1.6, 3.5);

const renderer = new THREE.WebGLRenderer({
    antialias: true
});

renderer.setSize(
    window.innerWidth,
    window.innerHeight
);

renderer.setPixelRatio(
    Math.min(window.devicePixelRatio, 1.5)
);

renderer.outputColorSpace = THREE.SRGBColorSpace;

document.getElementById("game").appendChild(
    renderer.domElement
);


// ==================================
// 2. 照明
// ==================================

const ambientLight = new THREE.HemisphereLight(
    0xffffff,
    0x8b735f,
    0.9
);

scene.add(ambientLight);

const directionalLight = new THREE.DirectionalLight(
    0xffe5c2,
    0.7
);

directionalLight.position.set(10, 15, 5);

scene.add(directionalLight);


// ==================================
// 3. マテリアル
// ==================================

function createMaterial(color) {

    return new THREE.MeshStandardMaterial({
        color: color,
        roughness: 0.85
    });

}


// ==================================
// 4. オブジェクト作成
// ==================================

function createBox(
    x, y, z,
    width, height, depth,
    material
) {

    const geometry = new THREE.BoxGeometry(
        width,
        height,
        depth
    );

    const mesh = new THREE.Mesh(
        geometry,
        material
    );

    mesh.position.set(x, y, z);

    scene.add(mesh);

    return mesh;

}


// ==================================
// 5. 木目テクスチャ
// ==================================

const woodCanvas = document.createElement("canvas");

woodCanvas.width = 512;
woodCanvas.height = 512;

const ctx = woodCanvas.getContext("2d");

ctx.fillStyle = "#9b704b";

ctx.fillRect(0, 0, 512, 512);

const woodColors = [
    "#a77b54",
    "#936844",
    "#b18a61",
    "#9e744d",
    "#ad8057"
];

for (let row = 0; row < 16; row++) {

    for (let col = 0; col < 4; col++) {

        const x = col * 128;
        const y = row * 32;

        ctx.fillStyle = woodColors[
            Math.floor(Math.random() * woodColors.length)
        ];

        ctx.fillRect(x, y, 128, 32);

        ctx.strokeStyle = "#68482e";
        ctx.lineWidth = 2;

        ctx.strokeRect(x, y, 128, 32);

        ctx.strokeStyle = "#795735";
        ctx.lineWidth = 1;

        for (let i = 0; i < 4; i++) {

            ctx.beginPath();

            ctx.moveTo(
                x + 5,
                y + 5 + i * 6
            );

            ctx.lineTo(
                x + 120,
                y + 5 + i * 6
            );

            ctx.stroke();
        }
    }
}

const woodTexture = new THREE.CanvasTexture(
    woodCanvas
);

woodTexture.colorSpace = THREE.SRGBColorSpace;

woodTexture.wrapS = THREE.RepeatWrapping;
woodTexture.wrapT = THREE.RepeatWrapping;

woodTexture.repeat.set(2, 3);

const woodMaterial = new THREE.MeshStandardMaterial({
    map: woodTexture,
    roughness: 0.85
});


// ==================================
// 6. 店内の床
// 横6m × 奥行9m
// ==================================

createBox(
    0, -0.05, 0,
    6, 0.1, 9,
    woodMaterial
);


// ==================================
// 7. 壁
// ==================================

const wallMaterial = createMaterial(
    0xd8b49a
);

// 奥の壁
createBox(
    0, 1.5, -4.5,
    6, 3, 0.1,
    wallMaterial
);

// 左の壁
createBox(
    -3, 1.5, 0,
    0.1, 3, 9,
    wallMaterial
);

// 右の壁
createBox(
    3, 1.5, 0,
    0.1, 3, 9,
    wallMaterial
);


// ==================================
// 8. 正面の入口
// 幅2m
// 左寄りに配置
// ==================================

// 入口の左側の壁
createBox(
    -2.6, 1.5, 4.5,
    0.8, 3, 0.1,
    wallMaterial
);

// 入口の右側の壁
createBox(
    1.4, 1.5, 4.5,
    3.2, 3, 0.1,
    wallMaterial
);

// 入口の上部
// 入口の高さは約2.2m
createBox(
    -1.2, 2.6, 4.5,
    2, 0.8, 0.1,
    wallMaterial
);


// ==================================
// 9. 天井
// ==================================

const ceilingMaterial = createMaterial(
    0xb9d8ee
);

createBox(
    0, 3, 0,
    6, 0.1, 9,
    ceilingMaterial
);


// ==================================
// 10. 外の住宅街
// ==================================

// 外の地面
const outsideGround = createMaterial(
    0x82a76b
);

createBox(
    0, -0.15, 15,
    50, 0.2, 50,
    outsideGround
);

// 道路
const roadMaterial = createMaterial(
    0x555555
);

createBox(
    0, -0.03, 10,
    30, 0.05, 5,
    roadMaterial
);

// 歩道
const sidewalkMaterial = createMaterial(
    0xbebebe
);

createBox(
    0, 0.02, 7,
    30, 0.1, 1
        , sidewalkMaterial
);

// 道路の白線
const lineMaterial = createMaterial(
    0xffffff
);

for (let x = -12; x <= 12; x += 5) {

    createBox(
        x, 0.01, 10,
        2, 0.03, 0.15,
        lineMaterial
    );

}


// ==================================
// 11. 住宅作成
// ==================================

function createHouse(x, z, color) {

    // 家の本体
    createBox(
        x, 1.5, z,
        5, 3, 4,
        createMaterial(color)
    );

    // 屋根
    const roof = new THREE.Mesh(
        new THREE.ConeGeometry(3.5, 2, 4),
        createMaterial(0x8b4937)
    );

    roof.position.set(
        x, 4, z
    );

    roof.rotation.y = Math.PI / 4;

    scene.add(roof);

    // 玄関ドア
    createBox(
        x, 0.9, z + 2.05,
        0.9, 1.8, 0.1,
        createMaterial(0x654321)
    );

    // 窓
    createBox(
        x - 1.5, 2, z + 2.05,
        1, 1, 0.1,
        createMaterial(0x8bd8ff)
    );

    createBox(
        x + 1.5, 2, z + 2.05,
        1, 1, 0.1,
        createMaterial(0x8bd8ff)
    );

}


// 住宅街の家
createHouse(
    -8, 15,
    0xf0d5b5
);

createHouse(
    0, 20,
    0xd8c4e8
);

createHouse(
    8, 15,
    0xf2c6c6
);

createHouse(
    -15, 22,
    0xd4e4c7
);

createHouse(
    15, 22,
    0xe8d7b8
);


// ==================================
// 12. 街路樹
// ==================================

function createTree(x, z) {

    // 幹
    createBox(
        x, 1, z,
        0.4, 2, 0.4,
        createMaterial(0x79502f)
    );

    // 葉
    const leaves = new THREE.Mesh(
        new THREE.SphereGeometry(1.3, 8, 8),
        createMaterial(0x3f8b42)
    );

    leaves.position.set(
        x, 3, z
    );

    scene.add(leaves);

}

createTree(-5, 8);
createTree(5, 8);
createTree(-12, 12);
createTree(12, 12);


// ==================================
// 13. プレイヤー操作
// ==================================

let yaw = 0;
let pitch = 0;

let moveX = 0;
let moveY = 0;

const keys = {};

window.addEventListener("keydown", e => {
    keys[e.key.toLowerCase()] = true;
});

window.addEventListener("keyup", e => {
    keys[e.key.toLowerCase()] = false;
});


// ==================================
// 14. スマホスティック
// ==================================

const joystick = document.getElementById(
    "joystick"
);

const stick = document.getElementById(
    "stick"
);

let joystickId = null;

joystick.addEventListener("pointerdown", e => {

    joystickId = e.pointerId;

    joystick.setPointerCapture(
        e.pointerId
    );

});

joystick.addEventListener("pointermove", e => {

    if (joystickId !== e.pointerId) return;

    const rect = joystick.getBoundingClientRect();

    let dx = e.clientX - (rect.left + 60);
    let dy = e.clientY - (rect.top + 60);

    const length = Math.sqrt(
        dx * dx + dy * dy
    );

    if (length > 40) {

        dx = dx / length * 40;
        dy = dy / length * 40;

    }

    moveX = dx / 40;
    moveY = dy / 40;

    stick.style.transform =
        `translate(${dx}px, ${dy}px)`;

});

function stopJoystick() {

    joystickId = null;

    moveX = 0;
    moveY = 0;

    stick.style.transform =
        "translate(0px, 0px)";
}

joystick.addEventListener(
    "pointerup",
    stopJoystick
);

joystick.addEventListener(
    "pointercancel",
    stopJoystick
);


// ==================================
// 15. 視点変更
// ==================================

const look = document.getElementById("look");

let lookId = null;

let lastX = 0;
let lastY = 0;

look.addEventListener("pointerdown", e => {

    lookId = e.pointerId;

    lastX = e.clientX;
    lastY = e.clientY;

    look.setPointerCapture(
        e.pointerId
    );

});

look.addEventListener("pointermove", e => {

    if (lookId !== e.pointerId) return;

    yaw -= (e.clientX - lastX) * 0.005;

    pitch -= (e.clientY - lastY) * 0.005;

    pitch = Math.max(
        -1.2,
        Math.min(1.2, pitch)
    );

    lastX = e.clientX;
    lastY = e.clientY;

});

look.addEventListener("pointerup", () => {
    lookId = null;
});

look.addEventListener("pointercancel", () => {
    lookId = null;
});


// ==================================
// 16. ゲームループ
// ==================================

function animate() {

    requestAnimationFrame(animate);

    let forward = moveY;
    let sideways = moveX;

    if (keys["w"] || keys["arrowup"]) {
        forward = -1;
    }

    if (keys["s"] || keys["arrowdown"]) {
        forward = 1;
    }

    if (keys["a"] || keys["arrowleft"]) {
        sideways = -1;
    }

    if (keys["d"] || keys["arrowright"]) {
        sideways = 1;
    }

    // 移動速度をアップ
    const speed = 0.08;

    camera.position.x += (
        Math.sin(yaw) * forward +
        Math.cos(yaw) * sideways
    ) * speed;

    camera.position.z += (
        Math.cos(yaw) * forward -
        Math.sin(yaw) * sideways
    ) * speed;

    // 店内と外を移動できる
    camera.position.x = Math.max(
        -2.8,
        Math.min(2.8, camera.position.x)
    );

    camera.position.z = Math.max(
        -15,
        Math.min(4.35, camera.position.z)
    );

    camera.rotation.order = "YXZ";

    camera.rotation.y = yaw;
    camera.rotation.x = pitch;

    renderer.render(
        scene,
        camera
    );

}


// ==================================
// 17. 起動
// ==================================

animate();


// ==================================
// 18. 画面サイズ変更
// ==================================

window.addEventListener("resize", () => {

    camera.aspect =
        window.innerWidth /
        window.innerHeight;

    camera.updateProjectionMatrix();

    renderer.setSize(
        window.innerWidth,
        window.innerHeight
    );

});

</script>

</body>
</html>
