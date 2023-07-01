# คู่มือทำ: X-O
คุณจะได้สร้างเกม X-O ในหนึ่งในการสอนนี้ และไม่จำเป็นต้องมีความรู้เกี่ยวกับ React มาก่อน คุณจะได้เรียนรู้เทคนิคที่เป็นพื้นฐานสำหรับการสร้างแอพใด ๆ บน React และเมื่อคุณเข้าใจอย่างลึกซึ้ง คุณจะได้ความเข้าใจใน React อย่างลึกซึ้ง.

### **บันทึก**

การสอนนี้เหมาะสำหรับผู้ที่ชอบการเรียนรู้ผ่านการปฏิบัติ และต้องการที่จะลงมือสร้างสิ่งที่สามารถจับต้องได้โดยเร็ว หากคุณชอบการเรียนรู้แต่ละแนวคิดทีละขั้นตอน คุณสามารถเริ่มต้นได้จาก[การอธิบาย UI.](https://react.dev/learn/describing-the-ui)

คำสอนนี้ได้ถูกแบ่งออกเป็นหลายๆ ส่วนเพื่อให้เข้าใจได้ง่ายขึ้น:
* [การจัดเตรียมเรื่องการตั้งค่าให้พร้อมสำหรับการเรียนในบทนี้](https://react.dev/learn/tutorial-tic-tac-toe#setup-for-the-tutorial) จะทำให้คุณมีจุดเริ่มต้นที่ดีในการติดตามบทเรียนต่อไป.
* [ในส่วนของภาพรวมนี้](https://react.dev/learn/tutorial-tic-tac-toe#overview) คุณจะได้เรียนรู้เกี่ยวกับหลักการพื้นฐานของ React ซึ่งประกอบด้วยคอมโพเนนต์ (components), พร็อพส์ (props), และสถานะ (state).
* [เมื่อคุณเสร็จสิ้นเกมนี้](https://react.dev/learn/tutorial-tic-tac-toe#completing-the-game) คุณจะได้เรียนรู้เกี่ยวกับเทคนิคที่ถูกใช้บ่อยที่สุดในการพัฒนาด้วย React.
*  [ขั้นตอนที่คุณเพิ่มความสามารถในการย้อนเวลา](https://react.dev/learn/tutorial-tic-tac-toe#adding-time-travel)ลงในเกมนี้จะทำให้คุณได้รับความเข้าใจที่ลึกซึ้งยิ่งขึ้นเกี่ยวกับส่วนที่ทำให้ React โดดเด่นจากเทคโนโลยีอื่น ๆ.
## งานที่คุณกำลังทำอยู่นี้คืออะไร?
คุณกำลังจะสร้างเกมส์ O-X ที่มีการตอบสนองต่อการใช้งานจากผู้ใช้ด้วยการใช้ React.

คุณสามารถดูผลลัพธ์ที่คุณจะได้รับหลังจากทำงานเสร็จสิ้นได้ที่นี่:
<table>
  <tr>
   <td width="50%">

```jsx
import { useState } from 'react';

function Square({ value, onSquareClick }) {
  return (
    <button className="square" onClick={onSquareClick}>
      {value}
    </button>
  );
}

function Board({ xIsNext, squares, onPlay }) {
  function handleClick(i) {
    if (calculateWinner(squares) || squares[i]) {
      return;
    }
    const nextSquares = squares.slice();
    if (xIsNext) {
      nextSquares[i] = 'X';
    } else {
      nextSquares[i] = 'O';
    }
    onPlay(nextSquares);
  }

  const winner = calculateWinner(squares);
  let status;
  if (winner) {
    status = 'Winner: ' + winner;
  } else {
    status = 'Next player: ' + (xIsNext ? 'X' : 'O');
  }

  return (
    <>
      <div className="status">{status}</div>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
        <Square value={squares[1]} onSquareClick={() => handleClick(1)} />
        <Square value={squares[2]} onSquareClick={() => handleClick(2)} />
      </div>
      <div className="board-row">
        <Square value={squares[3]} onSquareClick={() => handleClick(3)} />
        <Square value={squares[4]} onSquareClick={() => handleClick(4)} />
        <Square value={squares[5]} onSquareClick={() => handleClick(5)} />
      </div>
      <div className="board-row">
        <Square value={squares[6]} onSquareClick={() => handleClick(6)} />
        <Square value={squares[7]} onSquareClick={() => handleClick(7)} />
        <Square value={squares[8]} onSquareClick={() => handleClick(8)} />
      </div>
    </>
  );
}

export default function Game() {
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const [currentMove, setCurrentMove] = useState(0);
  const xIsNext = currentMove % 2 === 0;
  const currentSquares = history[currentMove];

  function handlePlay(nextSquares) {
    const nextHistory = [...history.slice(0, currentMove + 1), nextSquares];
    setHistory(nextHistory);
    setCurrentMove(nextHistory.length - 1);
  }

  function jumpTo(nextMove) {
    setCurrentMove(nextMove);
  }

  const moves = history.map((squares, move) => {
    let description;
    if (move > 0) {
      description = 'Go to move #' + move;
    } else {
      description = 'Go to game start';
    }
    return (
      <li key={move}>
        <button onClick={() => jumpTo(move)}>{description}</button>
      </li>
    );
  });

  return (
    <div className="game">
      <div className="game-board">
        <Board xIsNext={xIsNext} squares={currentSquares} onPlay={handlePlay} />
      </div>
      <div className="game-info">
        <ol>{moves}</ol>
      </div>
    </div>
  );
}

function calculateWinner(squares) {
  const lines = [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
    [0, 4, 8],
    [2, 4, 6],
  ];
  for (let i = 0; i < lines.length; i++) {
    const [a, b, c] = lines[i];
    if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
      return squares[a];
    }
  }
  return null;
}

```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/76c6a209-75df-4d11-9f62-69d3ff34def9">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/723948?file=/App.js&utm_medium=sandpack)

ถ้าคุณยังไม่เข้าใจโค้ดที่ใช้ หรือไม่คุ้นเคยกับไวยากรณ์ที่ใช้ในโค้ด, ไม่มีอะไรที่ควรกังวล! วัตถุประสงค์ของบทเรียนนี้คือเพื่อช่วยให้คุณเข้าใจ React และไวยากรณ์ที่ใช้ในการเขียน React.

เราแนะนำให้คุณลองดูเกม X-O ที่อยู่ด้านบนก่อนที่คุณจะดำเนินการกับบทเรียนต่อไปนี้ คุณจะสังเกตเห็นว่ามีรายการที่มีตัวเลขอยู่ทางด้านขวาของกระดานเกม รายการนี้แสดงประวัติของการเดินทางทั้งหมดที่เกิดขึ้นในเกม และรายการนี้จะได้รับการอัปเดตตามที่เกมมีการเดินทางใหม่ๆ.

หลังจากที่คุณได้ทดลองเล่นเกม X-O ที่เสร็จสมบูรณ์แล้ว, ให้คุณเลื่อนลงด้านล่าง ในบทเรียนนี้คุณจะเริ่มด้วยแม่แบบที่ง่ายขึ้น ขั้นตอนถัดไปของเราคือการเตรียมพร้อมให้คุณสามารถเริ่มสร้างเกมได้.

# การตั้งค่าสำหรับบทเรียน
คุณสามารถใช้ตัวแก้ไข้โค้ดสดในที่นี้ ด้วยการคลิกที่ "ลองเล่นได้ที่นี่" เพื่อเปิดเป็นแท็บใหม่ผ่านทางเว็บไซต์ CodeSandbox. CodeSandbox นี้ช่วยให้คุณสามารถเขียนโค้ดโดยตรงในเบราว์เซอร์และยังสามารถดูภาพรวมหรือตัวอย่างว่าแอปที่คุณสร้างจะปรากฏอย่างไรกับผู้ใช้งาน. และเมื่อคุณเปิดแท็บใหม่นั้น คุณจะเห็นพื้นที่สี่เหลี่ยมว่าง ๆ และโค้ดเริ่มต้นที่มีอยู่สำหรับบทเรียนนี้.

<table>
  <tr>
   <td width="50%">

```jsx
export default function Square() {
  return <button className="square">X</button>;
}
```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/4335e235-0c2a-41f3-b88b-1bd818593d59">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/ljg0t8?file=%2FApp.js&utm_medium=sandpack)

### **บันทึก**

คุณยังสามารถทำตามบทเรียนนี้โดยใช้เครื่องคอมพิวเตอร์ของคุณเองเป็นสภาพแวดล้อมในการพัฒนาโปรแกรม แต่ถ้าจะทำเช่นนี้ คุณต้องทำตามขั้นตอนต่อไปนี้:

1. ติดตั้ง [Node.js](https://nodejs.org/en)
2. คุณต้องเข้ามาในแท็บ CodeSandbox ที่คุณได้เปิดไว้ในขั้นตอนก่อนหน้านี้ และกดปุ่มที่อยู่ที่มุมซ้ายบนเพื่อเปิดเมนู จากนั้นเลือก **File > Export to ZIP** ในเมนูนั้นเพื่อดาวน์โหลดชุดไฟล์ทั้งหมดไปยังเครื่องคอมพิวเตอร์ของคุณแบบอัพไฟล์ ZIP
3. คุณต้องทำการแตกไฟล์ ZIP ที่ดาวน์โหลดมาแล้ว เปิด terminal หรือ command line ขึ้นมา และเปลี่ยน directory (cd) ไปยังโฟลเดอร์ที่คุณได้แตกไฟล์ ZIP ออกมา
4. คุณต้องใช้คำสั่ง `npm install` ใน terminal หรือ command line เพื่อติดตั้ง dependencies หรือเครื่องมือและไลบรารีที่จำเป็นสำหรับการพัฒนาแอปพลิเคชันของคุณ
5. คุณควรเรียกใช้คำสั่ง `npm start` จาก terminal หรือ command line เพื่อเริ่มต้นเซิร์ฟเวอร์ในเครื่องคุณ จากนั้นทำตามคำแนะนำที่มันแสดงให้เพื่อเปิดและดูโค้ดที่ทำงานในเบราว์เซอร์.

ถ้าคุณเจอปัญหาหรือความยากลำบากในการตั้งค่าสิ่งที่ต้องใช้ในเครื่องคอมพิวเตอร์ของคุณ, อย่าให้มันทำให้คุณหยุดก้าว. คุณสามารถติดตามบทเรียนหรือการสอนผ่านทางออนไลน์ได้ และจากนั้นคุณสามารถลองทำการตั้งค่าให้กับเครื่องของคุณใหม่อีกครั้งเมื่อคุณมีเวลาในภายหลัง.

# Overview
ตอนนี้คุณพร้อมแล้ว มาดูภาพรวมของ React กัน!
## ตรวจสอบโค้ดเริ่มต้น
ใน CodeSandbox คุณจะเห็นสามส่วนหลัก:

<img width="50%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/e8dacb01-5c25-45f3-9019-67e3662ca998">

1. ส่วนแสดงรายการของไฟล์และโฟลเดอร์ที่มีในโปรเจคของคุณ เช่น ไฟล์ `App.js`, `index.js`, `styles.css` และโฟลเดอร์ที่ชื่อว่า `public` ซึ่งเป็นส่วนประกอบสำคัญที่ใช้ในการพัฒนาแอปพลิเคชัน.
2. ตัวแก้ไขโค้ดเป็นเครื่องมือที่ทำให้คุณสามารถดูและแก้ไขโค้ดที่อยู่ในไฟล์ที่คุณเลือกได้. ทุกครั้งที่คุณเลือกไฟล์ที่ต่างกัน โค้ดในไฟล์นั้นๆจะแสดงขึ้นมาให้คุณเห็นและแก้ไขได้ในตัวแก้ไขโค้ด.
3. ส่วนของเบราว์เซอร์ในแพลตฟอร์มนี้จะแสดงให้เห็นว่าเมื่อโค้ดที่คุณเขียนถูกนำไปใช้งานจริง จะมีหน้าตาอย่างไร ซึ่งเป็นการทดสอบและตรวจสอบผลลัพธ์ของการเขียนโค้ดของคุณได้ทันที

ในส่วนของไฟล์ **(Files section)** คุณควรเลือกไฟล์ชื่อ `App.js` และในส่วนของเครื่องมือแก้ไขโค้ด (code editor) คุณจะเห็นเนื้อหาหรือโค้ดที่อยู่ในไฟล์ App.js นั้น: 

```jsx
export default function Square() {
  return <button className="square">X</button>;
}
```
ในส่วนของเบราว์เซอร์ (browser section) คุณควรจะเห็นภาพแสดงขึ้นมาเป็นสี่เหลี่ยมที่มีเครื่องหมาย X อยู่ภายใน.

<img width="70" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/21e7c887-3752-467e-988d-add1c77421cf">

ในขั้นตอนนี้เราจะมาดูข้อมูลที่อยู่ในไฟล์ต่าง ๆ ของโค้ดเริ่มต้นที่เรามีอยู่นี้กัน.

### `App.js`
โค้ดที่อยู่ในไฟล์ `App.js` จะสร้างสิ่งที่เรียกว่า "คอมโพเนนท์" ซึ่งในเวลาของ React, คอมโพเนนท์คือส่วนของโค้ดที่สามารถนำมาใช้ซ้ำ และแทนส่วนหนึ่งของหน้าจอที่ผู้ใช้จะเห็น (user interface หรือ UI) คอมโพเนนท์เหล่านี้จะถูกใช้ในการสร้าง, จัดการ, และอัปเดตส่วนต่าง ๆ ของ UI ในแอพของเรา ต่อไปเราจะมาดูรายละเอียดของคอมโพเนนท์ทีละบรรทัดเพื่อทำความเข้าใจว่าทำงานอย่างไร.

```jsx
export default function Square() {
  return <button className="square">X</button>;
}
```

บรรทัดแรกของโค้ดจะสร้างฟังก์ชันที่ชื่อว่า `Square`. การใช้คำว่า `export` ใน JavaScript จะทำให้ฟังก์ชันนี้สามารถเรียกใช้งานจากไฟล์อื่น ๆ ได้ ส่วนคำว่า `default` จะบอกกับไฟล์อื่น ๆ ที่เรียกใช้งานโค้ดนี้ว่า ฟังก์ชันนี้คือฟังก์ชันหลักที่มีอยู่ในไฟล์นี้.

```jsx
export default function Square() {
  return <button className="square">X</button>;
}
```

บรรทัดที่สองจะส่งคืนปุ่มเป็นผลลัพธ์ คำว่า `return` ใน JavaScript แปลว่าสิ่งที่ตามมาจะถูกส่งกลับเป็นผลลัพธ์จากฟังก์ชันนี้ `<button>` เป็นองค์ประกอบ JSX ซึ่งเป็นการผสมระหว่างโค้ด JavaScript และแท็ก HTML เพื่ออธิบายว่าคุณต้องการแสดงอะไรบนหน้าจอ `className="square"` เป็นคุณสมบัติของปุ่มที่บอก CSS ว่าควรตกแต่งปุ่มอย่างไร `X` คือข้อความที่จะแสดงภายในปุ่ม และ `</button>` เป็นการปิดแท็กของ JSX คือการบอกว่าข้อความหรือโค้ดที่ตามมาจะไม่อยู่ภายในปุ่มนี้.

### `styles.css`
คลิกที่ไฟล์ที่มีชื่อเรียกว่า `styles.css` ในส่วนของ Files ของ CodeSandbox ไฟล์นี้กำหนดรูปแบบสไตล์สำหรับแอป React ของคุณ ตัวเลือก CSS สองตัวแรก (`*` และ `body`) จะกำหนดรูปแบบสำหรับส่วนใหญ่ของแอปของคุณ ในขณะที่ตัวเลือก `.square` จะกำหนดรูปแบบสำหรับคอมโพเนนต์ที่มีคุณสมบัติ `className` กำหนดเป็น `square` ในโค้ดของคุณ สิ่งนี้จะตรงกับปุ่มในคอมโพเนนต์ Square ที่มีในไฟล์ `App.js`.

### `index.js`
คลิกที่ไฟล์ที่มีชื่อว่า `index.js` ที่อยู่ในส่วน Files ของ CodeSandbox แม้ว่าคุณจะไม่ได้ทำการแก้ไขไฟล์นี้ระหว่างที่คุณทำตามทิวทัศน์ แต่มันเป็นสะพานที่เชื่อมคอมโพเนนต์ที่คุณสร้างในไฟล์ `App.js` กับเว็บบราวเซอร์

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import './styles.css';

import App from './App';
```
บรรทัดที่ 1-5 นำทุกส่วนที่จำเป็นทั้งหมดมาประกอบรวมกัน:
* React
* ไลบรารีของ React ที่ใช้สื่อสารกับเว็บบราวเซอร์คือ React DOM
* สไตล์หรือรูปแบบการแสดงผลของคอมโพเนนท์ในแอปของคุณ
* ส่วนหนึ่งของโค้ดที่คุณสร้างในไฟล์ `App.js` ซึ่งเป็นหน่วยงานหลักในการสร้างแอปพลิเคชั่น React

ส่วนที่เหลือของไฟล์นี้เป็นการรวบรวมทุกส่วนที่จำเป็น แล้วนำไปแทรกเข้าไปในไฟล์ `index.html` ที่อยู่ในโฟลเดอร์ชื่อ `public` ซึ่งเป็นขั้นตอนสุดท้ายในการสร้างแอปของคุณ

## Building the board

กลับไปที่ App.js  นี่คือที่ที่คุณจะทำงานและเรียนรู้อยู่ในส่วนที่เหลือของการสอนนี้

กระดานของเรามีแค่ช่องสี่เหลี่ยมเดียว, แต่เราต้องการทั้งหมด 9 ช่อง! หากคุณลองคัดลอกและวางช่องสี่เหลี่ยมของคุณเพื่อสร้างช่องสี่เหลี่ยมทั้งสองอันดังนี้:

```jsx
export default function Square() {
  return <button className="square">X</button><button className="square">X</button>;
}
```

ถ้าคุณพยายามที่จะคัดลอกและวางช่องสี่เหลี่ยมเพื่อสร้างสองช่องสี่เหลี่ยม, ระบบจะแสดงข้อผิดพลาด:

![image](https://github.com/pok9/learn_react/assets/47868032/f8d68d05-27b4-40bc-8242-b04007ee6b7f)

React components จำเป็นต้องการให้คืนค่าเป็น JSX element เดียวเท่านั้น, ไม่ใช่หลาย JSX elements ที่อยู่ติดกัน เช่น สองปุ่ม แต่เราสามารถใช้ fragments (`<>` และ `</>`) เพื่อห่อหุ้มหลาย JSX elements ที่อยู่ติดกันได้ ซึ่งจะช่วยให้ไม่เกิดข้อผิดพลาดในระบบ ดังนี้:

```jsx
export default function Square() {
  return (
    <>
      <button className="square">X</button>
      <button className="square">X</button>
    </>
  );
}
```
ตอนนี้คุณควรจะเห็น:

![image](https://github.com/pok9/learn_react/assets/47868032/f7d71435-f48a-4d48-ae75-ae2ac89a42b8)

เยี่ยม! ตอนนี้คุณเพียงแค่ทำการคัดลอกและวางซ้ำๆ เพื่อเพิ่มสี่เหลี่ยมเป็นจำนวนเก้าช่องและ...

![image](https://github.com/pok9/learn_react/assets/47868032/0154338c-b37c-4970-96bb-7209bae3e27e)

โฮ้! สี่เหลี่ยมทั้งหมดของเราต่อเนื่องกันเป็นแถวเดียว, แต่เราต้องการให้มันเป็นรูปตารางเพื่อใช้สำหรับบอร์ด ในการแก้ปัญหานี้, เราต้องจัดสี่เหลี่ยมเหล่านี้เป็นแถวๆ โดยใช้ `div`s และเพิ่มคลาส CSS เมื่อเรากำลังทำแบบนี้, เราควรจะตั้งชื่อเลขที่สำหรับแต่ละสี่เหลี่ยม เพื่อให้แน่ใจว่าเราทราบว่าแต่ละสี่เหลี่ยมถูกจัดเรียงอย่างไร

ในไฟล์ `App.js` คุณควรปรับปรุง component `Square` ให้มีลักษณะดังนี้:

```jsx
export default function Square() {
  return (
    <>
      <div className="board-row">
        <button className="square">1</button>
        <button className="square">2</button>
        <button className="square">3</button>
      </div>
      <div className="board-row">
        <button className="square">4</button>
        <button className="square">5</button>
        <button className="square">6</button>
      </div>
      <div className="board-row">
        <button className="square">7</button>
        <button className="square">8</button>
        <button className="square">9</button>
      </div>
    </>
  );
}
```

CSS ที่กำหนดอยู่ในไฟล์ styles.css จะกำหนดลักษณะทางมุมมอง (styles) ให้กับ divs ที่มี className ว่า "board-row". ตอนนี้ที่คุณได้จัดกลุ่ม components ของคุณเป็นแถวๆ โดยใช้ divs ที่มีการกำหนดลักษณะ (styled) แล้ว คุณก็จะได้กระดานเกม X-O ที่คุณต้องการ:

![image](https://github.com/pok9/learn_react/assets/47868032/2831fd6b-a950-499c-94fd-207400f02c2f)

แต่ตอนนี้คุณก็มีปัญหาขึ้นมา คือ component ที่คุณตั้งชื่อว่า Square, จริงๆ แล้วไม่ได้เป็นสี่เหลี่ยมจตุรัสอีกต่อไป มาแก้ไขปัญหานี้ด้วยการเปลี่ยนชื่อเป็น Board:

```jsx
export default function Board() {
  //...
}
```

ณ จุดนี้ โค้ดของคุณควรจะมีลักษณะคล้ายๆ ดังนี้:

<table>
  <tr>
   <td width="50%">

```jsx
export default function Board() {
  return (
    <>
      <div className="board-row">
        <button className="square">1</button>
        <button className="square">2</button>
        <button className="square">3</button>
      </div>
      <div className="board-row">
        <button className="square">4</button>
        <button className="square">5</button>
        <button className="square">6</button>
      </div>
      <div className="board-row">
        <button className="square">7</button>
        <button className="square">8</button>
        <button className="square">9</button>
      </div>
    </>
  );
}

```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/f5465459-e043-435f-9704-1cbde760aa78">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/8gvtku?file=%2FApp.js&utm_medium=sandpack)

### **บันทึก**

หืม... นั่นเป็นการพิมพ์ที่มากมาย! แต่ไม่ต้องกังวล คุณสามารถคัดลอกและวางโค้ดจากหน้านี้ได้ อย่างไรก็ตาม ถ้าคุณกำลังมองหาความท้าทายที่เล็กน้อย เราแนะนำให้คุณลองพิมพ์โค้ดด้วยตัวคุณเองอย่างน้อยหนึ่งครั้ง ก่อนที่คุณจะเริ่มคัดลอก.

## การส่งข้อมูลผ่าน props

คุณไม่จำเป็นต้องคัดลอกและวางโค้ดเหมือนกันหลายครั้ง. React ช่วยให้คุณสร้างคอมโพเนนต์ที่สามารถใช้ซ้ำเพื่อป้องกันการสร้างโค้ดที่ซับซ้อนและซ้ำซ้อน. ด้วยวิธีนี้, คุณสามารถสร้างคอมโพเนนต์ที่จะอัปเดตค่าของช่องสี่เหลี่ยมเมื่อมีการคลิก.

ขั้นแรก คุณจะสร้างคอมโพเนนต์ใหม่ชื่อว่า Square โดยการคัดลอกโค้ดของช่องสี่เหลี่ยมแรกจากคอมโพเนนต์ Board ของคุณ. โค้ดที่คุณจะคัดลอกคือ <button className="square">1</button> แล้ววางลงไปในคอมโพเนนต์ Square ใหม่ของคุณ:

```jsx
function Square() {
  return <button className="square">1</button>;
}

export default function Board() {
  // ...
}
```
จากนั้นคุณจะอัปเดตคอมโพเนนต์ Board ให้แสดงคอมโพเนนต์ Square ที่คุณสร้างขึ้นด้วยการใช้ไวยากรณ์ JSX:

```jsx
// ...
export default function Board() {
  return (
    <>
      <div className="board-row">
        <Square />
        <Square />
        <Square />
      </div>
      <div className="board-row">
        <Square />
        <Square />
        <Square />
      </div>
      <div className="board-row">
        <Square />
        <Square />
        <Square />
      </div>
    </>
  );
}
```
คอมโพเนนต์ของเราที่เราสร้างขึ้นเอง เช่น `Board` และ `Square` ต้องใช้ตัวอักษรตัวพิมพ์ใหญ่เป็นตัวเริ่มต้น ซึ่งมันไม่เหมือนกับการทำงานกับแท็ก `div` ทั่วไปในบราวเซอร์

มาดูกันเถอะ:

![image](https://github.com/pok9/learn_react/assets/47868032/4a50ec37-d6c2-4e02-8955-13a535637875)


โอ้ไม่! คุณได้สูญเสียตัวเลขที่เคยปรากฎอยู่ในแต่ละช่องไปแล้ว ทุกช่องตอนนี้แสดงข้อความว่า "1" หากจะแก้ไขปัญหานี้ คุณจะต้องใช้ props (คุณสมบัติ) เพื่อส่งค่าที่แต่ละช่องควรมีจาก component `แม่ (Board)` ไปยัง component `ลูก (Square)` ของมัน

อัปเดต component `Square` เพื่ออ่านค่า prop ที่คุณจะส่งจาก `Board`:

```jsx
function Square({ value }) {
  return <button className="square">1</button>;
}
```

ฟังก์ชัน `Square({ value })` แสดงว่า component Square สามารถรับ prop ที่ชื่อว่า `value` จาก component อื่นได้.

ตอนนี้คุณต้องการแสดงค่าที่ได้รับนี้แทนที่จะแสดงเลข `1` ภายในทุกๆ ช่อง คุณลองทำดูแบบนี้:

```jsx
function Square({ value }) {
  return <button className="square">value</button>;
}
```
อ๊ะ, นี่ไม่ใช่สิ่งที่คุณต้องการ:

![image](https://github.com/pok9/learn_react/assets/47868032/40c86dd7-fdd3-40f2-90fb-65676a51a226)

คุณต้องการแสดงผลตัวแปร JavaScript ที่ชื่อว่า `value` จาก component ของคุณ ไม่ใช่ข้อความ "value" ถ้าคุณต้องการ "เข้าสู่โหมด JavaScript" จาก JSX, คุณจะต้องใช้วงเล็บปีกกา {}. ให้เพิ่มวงเล็บปีกกา {} รอบ `value` ใน JSX ดังนี้:

```jsx
function Square({ value }) {
  return <button className="square">{value}</button>;
}
```
หากคุณได้ทำตามขั้นตอนที่ได้กล่าวมาแล้ว หน้าจอของคุณควรจะแสดงกระดานที่ยังไม่มีอะไรเลย หรือว่างเปล่าอยู่

![image](https://github.com/pok9/learn_react/assets/47868032/98406a08-d891-4c7b-9ace-5bd52015e297)

เหตุผลที่ทำให้คุณเห็นกระดานว่างเปล่าอยู่เพราะคอมโพเนนต์ `Board` ยังไม่ได้ส่งค่าผ่าน prop ที่ชื่อ `value` ไปยังแต่ละคอมโพเนนต์ `Square` ที่มันสร้างขึ้น ดังนั้นเราจะต้องแก้ปัญหานี้ด้วยการเพิ่ม prop `value` ให้กับทุกๆ คอมโพเนนต์ `Square` ที่ถูกสร้างขึ้นโดยคอมโพเนนต์ `Board`

```jsx
export default function Board() {
  return (
    <>
      <div className="board-row">
        <Square value="1" />
        <Square value="2" />
        <Square value="3" />
      </div>
      <div className="board-row">
        <Square value="4" />
        <Square value="5" />
        <Square value="6" />
      </div>
      <div className="board-row">
        <Square value="7" />
        <Square value="8" />
        <Square value="9" />
      </div>
    </>
  );
}
```
ตอนนี้คุณควรจะเห็นตารางแสดงตัวเลขอีกครั้ง นั่นคือ:

![image](https://github.com/pok9/learn_react/assets/47868032/3ad41397-fbd9-457d-a012-db356b9d3696)

หลังจากที่คุณได้ทำการปรับปรุงแล้ว โค้ดของคุณควรจะดูเหมือนประมาณนี้.

<table>
  <tr>
   <td width="50%">

```jsx
function Square({ value }) {
  return <button className="square">{value}</button>;
}

export default function Board() {
  return (
    <>
      <div className="board-row">
        <Square value="1" />
        <Square value="2" />
        <Square value="3" />
      </div>
      <div className="board-row">
        <Square value="4" />
        <Square value="5" />
        <Square value="6" />
      </div>
      <div className="board-row">
        <Square value="7" />
        <Square value="8" />
        <Square value="9" />
      </div>
    </>
  );
}


```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/4e879a64-e9a2-43a3-910d-8b7f4d307f05">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/x219pb?file=/App.js&utm_medium=sandpack)

## Making an interactive component

เรากำลังจะทำให้ตรงที่เราคลิกลงไปในคอมโพเนนต์ `Square` แสดงออกมาเป็น `X` ทำโดยการสร้างฟังก์ชันที่เรียกว่า `handleClick` ใน `Square` จากนั้นเราจะเพิ่มข้อมูล `onClick` ใน props ของปุ่มใน JSX ที่ถูกส่งกลับมาจากคอมโพเนนต์ `Square`.

```jsx
function Square({ value }) {
  function handleClick() {
    console.log('clicked!');
  }

  return (
    <button
      className="square"
      onClick={handleClick}
    >
      {value}
    </button>
  );
}
```
ถ้าคุณคลิกที่สี่เหลี่ยมตอนนี้ คุณจะเห็นข้อความ `clicked!'` ปรากฏขึ้นในแท็บ Console ที่อยู่ด้านล่างของส่วนเบราว์เซอร์ในโปรแกรม CodeSandbox ถ้าคุณคลิกที่สี่เหลี่ยมนั้นหลายครั้ง คุณจะเห็นข้อความ `clicked!'` ถูกบันทึกซ้ำอีก แต่ไม่ใช่ว่าการคลิกที่สี่เหลี่ยมหลายครั้งจะทำให้ข้อความ `clicked!'` ปรากฏเพิ่มเติมบน console แทนที่จะมีตัวนับที่เพิ่มขึ้นแสดงข้างๆ ข้อความ "clicked!'" ในการบันทึกครั้งแรกของคุณ นี่คือวิธีการทำงานของการบันทึกใน console ที่เหมือนกันมากกว่าหนึ่งครั้ง.

### **บันทึก**

ถ้าคุณกำลังทำตามคู่มือนี้โดยใช้เครื่องคอมพิวเตอร์ของคุณเอง คุณจำเป็นต้องเปิด "Console" บนเว็บบราว์เซอร์ของคุณ เป็นต้น ถ้าคุณใช้เบราว์เซอร์ Google Chrome คุณสามารถดู "Console" ด้วยการกดปุ่ม Shift + Ctrl + J (สำหรับระบบปฏิบัติการ Windows หรือ Linux) หรือ กดปุ่ม Option + ⌘ + J (สำหรับระบบปฏิบัติการ macOS)

ในขั้นตอนต่อไป, คุณต้องการให้ส่วนประกอบ "Square" (หรือ ช่อง) จำได้ว่ามันถูกคลิก และป้อนเครื่องหมาย "X" ลงไป ในการจำสิ่งต่าง ๆ เหล่านี้ ส่วนประกอบของ React จะใช้คุณสมบัติที่เรียกว่า "สถานะ" (state) เพื่อทำการจำสิ่งต่าง ๆ เหล่านี้ได้.

ทำการนำเข้าฟังก์ชัน useState ในส่วนหัวของไฟล์ ต่อมาคุณควรจะลบคุณสมบัติที่ชื่อว่า 'value' ออกจากส่วนประกอบ Square และแทนที่ด้วยการเพิ่มบรรทัดใหม่ที่แรกๆ ในส่วนประกอบ Square ซึ่งบรรทัดใหม่นี้จะเรียกฟังก์ชัน useState และฟังก์ชันนี้จะส่งค่ากลับมาเป็นตัวแปร state ที่ชื่อว่า 'value'.

```jsx
import { useState } from 'react';

function Square() {
  const [value, setValue] = useState(null);

  function handleClick() {
    //...
```

ตัวแปร 'value' นั้นถูกใช้เพื่อเก็บค่า และฟังก์ชัน 'setValue' นั้นสามารถใช้เปลี่ยนค่าให้กับ 'value'. ในที่นี้ เราใช้ค่า null เป็นค่าเริ่มต้นสำหรับตัวแปรสถานะ (state) 'value' นั่นคือเรากำหนดให้ 'value' เริ่มต้นที่ค่า null.

เนื่องจากคอมโพเนนต์ Square ไม่ยอมรับ props อีกต่อไป, คุณจะต้องลบ props ที่ชื่อ 'value' ออกจากทุก ๆ คอมโพเนนต์ Square ทั้งเก้าตัว ที่สร้างโดยคอมโพเนนต์ Board:

```jsx
// ...
export default function Board() {
  return (
    <>
      <div className="board-row">
        <Square />
        <Square />
        <Square />
      </div>
      <div className="board-row">
        <Square />
        <Square />
        <Square />
      </div>
      <div className="board-row">
        <Square />
        <Square />
        <Square />
      </div>
    </>
  );
}
```
ตอนนี้คุณจะทำการเปลี่ยนแปลงให้คอมโพเนนต์ Square แสดง "X" เมื่อถูกคลิก ทำการแทนที่ console.log("clicked!"); ด้วย setValue('X'); ตอนนี้คอมโพเนนต์ Square ของคุณจะมีลักษณะดังนี้:

```jsx
function Square() {
  const [value, setValue] = useState(null);

  function handleClick() {
    setValue('X');
  }

  return (
    <button
      className="square"
      onClick={handleClick}
    >
      {value}
    </button>
  );
}
```
เมื่อคุณเรียกฟังก์ชัน setValue ผ่านทาง onClick, คุณกำลังสั่งให้ React ทำการวาด Square ใหม่ทุกครั้งที่ปุ่ม <button> ถูกคลิก หลังจากที่การอัปเดตเกิดขึ้น, ค่าของ Square จะถูกเปลี่ยนเป็น 'X', ทำให้คุณสามารถเห็น "X" ปรากฏบนบอร์ดเกม ลองคลิกที่ Square ใด ๆ แล้วคุณจะเห็นว่า "X" ได้ปรากฏขึ้นมา

![image](https://github.com/pok9/learn_react/assets/47868032/d5d5e4fd-ec04-4751-88a4-e6ee6e828ac9)

แต่ละ Square มีสถานะของตัวเอง: ค่าที่เก็บในแต่ละ Square จะไม่สัมพันธ์กับ Square อื่น ๆ ทั้งหมด เมื่อคุณเรียกฟังก์ชัน set ในคอมโพเนนต์, React จะอัปเดตคอมโพเนนต์ลูกอัตโนมัติให้เช่นกัน

หลังจากที่คุณทำการเปลี่ยนแปลงตามที่กล่าวข้างต้น, โค้ดของคุณจะดูเหมือนนี้:

<table>
  <tr>
   <td width="50%">

```jsx
import { useState } from 'react';

function Square() {
  const [value, setValue] = useState(null);

  function handleClick() {
    setValue('X');
  }

  return (
    <button
      className="square"
      onClick={handleClick}
    >
      {value}
    </button>
  );
}

export default function Board() {
  return (
    <>
      <div className="board-row">
        <Square />
        <Square />
        <Square />
      </div>
      <div className="board-row">
        <Square />
        <Square />
        <Square />
      </div>
      <div className="board-row">
        <Square />
        <Square />
        <Square />
      </div>
    </>
  );
}
```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/472197a0-967a-4203-85fe-f4d4244c1465">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/s7iips?file=%2FApp.js&utm_medium=sandpack)

## React Developer Tools

React DevTools ช่วยให้คุณตรวจสอบ props และ state ของคอมโพเนนท์ React ของคุณ คุณสามารถหาแท็บ React DevTools ได้ที่ด้านล่างของส่วนเบราว์เซอร์ใน CodeSandbox:

![image](https://github.com/pok9/learn_react/assets/47868032/ea4f92af-7c5c-4f0f-a515-c96c6b3ea1e5)

เพื่อตรวจสอบคอมโพเนนท์เฉพาะบนหน้าจอ, ใช้ปุ่มที่อยู่ที่มุมบนซ้ายของ React DevTools:

![devtools-select](https://github.com/pok9/learn_react/assets/47868032/d31d1850-d38d-407d-9160-9d34d1b58e1b)

### **บันทึก**

ถ้าคุณกำลังพัฒนาโปรแกรมในคอมพิวเตอร์ของตัวเอง, คุณสามารถเพิ่ม React DevTools เป็นส่วนเสริมของเว็บบราว์เซอร์ Chrome, Firefox หรือ Edge ได้ เมื่อติดตั้งส่วนเสริมแล้ว, คุณจะเห็นแท็บชื่อ 'Components' ปรากฏขึ้นในเครื่องมือสำหรับนักพัฒนา (Developer Tools) บนเว็บบราว์เซอร์ของคุณ เมื่อเปิดเว็บไซต์ที่ใช้ React อยู่

# Completing the game 

จนถึงตอนนี้, คุณมีส่วนประกอบพื้นฐานทั้งหมดสำหรับเกม X-O ของคุณแล้ว สำหรับการสร้างเกมที่สมบูรณ์, ตอนนี้คุณต้องมีการสลับกันวาง "X" และ "O" บนกระดาน, และคุณต้องมีวิธีที่จะระบุผู้ชนะเกม.

## Lifting state up 
ในขณะนี้ ทุกคอมโพเนนต์ `Square` มีสถานะของตัวเองที่ถูกเก็บไว้ ซึ่งสถานะนี้คือการกำหนดว่าใครเป็นผู้เล่นของ Square นั้น ("X" หรือ "O") แต่ถ้าเราต้องการที่จะตรวจสอบว่าใครเป็นผู้ชนะในเกม X-O คอมโพเนนต์ `Board` ต้องมีวิธีที่จะรู้สถานะของทุกคอมโพเนนต์ `Square` ทั้ง 9 คอมโพเนนต์ที่มีอยู่ นั่นคือ ต้องมีวิธีที่จะรวมสถานะของทุก Square เข้าด้วยกันใน Board นั้นๆ

การจัดการสถานะของเกมนั้น คุณอาจจะคิดว่าต้องไปถามสถานะจากแต่ละ "ช่อง" หรือ `Square` ในเกม แต่วิธีนั้นทำให้โค้ดยากต่อการทำความเข้าใจ และยิ่งขยายขึ้นมาก ที่น่ากลัวที่สุดคือมันเป็นโค้ดที่มีโอกาสเกิดข้อผิดพลาดและยากที่จะปรับปรุงได้

แทนที่จะทำแบบนั้น เราแนะนำวิธีที่ดีกว่าคือ เราควรเก็บสถานะของเกมทั้งหมดใน "กระดาน" หรือ `Board` ที่เป็นคอมโพเนนต์หลัก แทนที่จะเก็บที่แต่ละ "ช่อง" หรือ `Square` ด้วยวิธีนี้ "กระดาน" จะสามารถบอกแต่ละ "ช่อง" ว่าจะต้องแสดงอะไรออกมาให้เห็น ได้ผ่านการส่ง prop ให้ เหมือนกับวิธีที่คุณส่งตัวเลขให้แต่ละ "ช่อง" ในตอนแรก.


ถ้าคุณต้องการให้คอมโพเนนต์ย่อยหลาย ๆ ตัวแชร์ข้อมูลกัน หรือต้องการให้คอมโพเนนต์ย่อยสองตัวสามารถสื่อสารกันได้ ควรประกาศสถานะที่ทั้งสองคอมโพเนนต์ย่อยใช้ร่วมกันในคอมโพเนนต์แม่ (parent component) แทน หลังจากนั้น คอมโพเนนต์แม่สามารถส่งสถานะที่แชร์ร่วมกันนี้กลับไปยังคอมโพเนนต์ย่อยโดยใช้ props ทำให้ข้อมูลที่คอมโพเนนต์ย่อยแชร์ร่วมกันสามารถเข้ากันได้และมีความสัมพันธ์ที่ถูกต้องกับคอมโพเนนต์แม่ของมัน.

การยกสถานะขึ้นไปที่คอมโพเนนต์ที่อยู่ระดับบน นั่นคือการนำข้อมูลหรือสถานะที่อยู่ในคอมโพเนนต์ย่อย ไปจัดเก็บที่คอมโพเนนต์ที่อยู่ระดับบนกว่า ซึ่งเป็นวิธีที่ทำบ่อยเมื่อคุณทำการปรับโครงสร้างหรือปรับปรุงคอมโพเนนต์ใน React. สรุปง่ายๆคือ คุณจะนำสถานะที่คอมโพเนนต์ย่อยจัดการเอง ไปให้คอมโพเนนต์ที่อยู่ระดับบน หรือคอมโพเนนต์แม่ จัดการแทน เพื่อให้ง่ายต่อการควบคุมและจัดการข้อมูล.

ขั้นตอนนี้เราจะมาปรับปรุงคอมโพเนนต์ `Board` โดยการเพิ่มสถานะที่ชื่อว่า `squares` ลงไป สถานะนี้จะเป็นอาร์เรย์ที่มี 9 ช่องว่าง แต่ละช่องว่างนี้คือสี่เหลี่ยมย่อยทั้งหมดในเกมหมากรุกของเรา ในตอนแรก เราจะใช้ค่า null เพื่อบอกว่าสี่เหลี่ยมย่อยนี้ยังไม่มีการวางหมากฮอสทั้ง "X" และ "O" ลงไป

```jsx
// ...
export default function Board() {
  const [squares, setSquares] = useState(Array(9).fill(null));
  return (
    // ...
  );
}
```

คำสั่ง Array(9).fill(null) จะสร้างอาร์เรย์ที่มีสมาชิกทั้งหมด 9 ตัว โดยกำหนดให้แต่ละตัวมีค่าเริ่มต้นเป็น null การใช้ useState() รอบด้านนอกของคำสั่งนี้จะประกาศตัวแปรสถานะที่ชื่อว่า squares และให้ค่าเริ่มต้นเป็นอาร์เรย์ที่เราสร้างขึ้นมานี้ ในอาร์เรย์ squares นี้ แต่ละสมาชิกจะตรงกับค่าที่เก็บในแต่ละสี่เหลี่ยมย่อย จนกระทั่งเวลาที่เราได้ลงหมากฮอสลงในสี่เหลี่ยมย่อยเหล่านี้ อาร์เรย์ squares จะเปลี่ยนเป็นแบบนี้:

```jsx
['O', null, 'X', 'X', 'X', 'O', 'O', null, null]
```

สำหรับขั้นตอนต่อไปนี้, คอมโพเนนต์ "Board" ของคุณต้องส่งค่าที่เป็นสถานะของตัวเองไปยังแต่ละคอมโพเนนต์ "Square" ที่เข้าไปเกี่ยวข้องกับการเรนเดอร์ สิ่งนี้คือการส่ง prop ที่ชื่อว่า "value" ลงไปยังแต่ละคอมโพเนนต์ "Square" ให้แต่ละ "Square" สามารถรับค่าสถานะของตัวเองจาก "Board" และแสดงผลออกมาตามสถานะที่ได้รับมาจาก "Board".

```jsx
export default function Board() {
  const [squares, setSquares] = useState(Array(9).fill(null));
  return (
    <>
      <div className="board-row">
        <Square value={squares[0]} />
        <Square value={squares[1]} />
        <Square value={squares[2]} />
      </div>
      <div className="board-row">
        <Square value={squares[3]} />
        <Square value={squares[4]} />
        <Square value={squares[5]} />
      </div>
      <div className="board-row">
        <Square value={squares[6]} />
        <Square value={squares[7]} />
        <Square value={squares[8]} />
      </div>
    </>
  );
}
```

ต่อไป, คุณจะต้องแก้ไขคอมโพเนนต์ "Square" เพื่อรับ prop ที่ชื่อ "value" จากคอมโพเนนต์ "Board". สิ่งนี้จะทำให้คุณต้องลบสถานะของ "value" ที่ "Square" ติดตามอยู่ด้วยตัวเอง และเปลี่ยนค่า prop ในปุ่ม "onClick" ที่ "Square" นั้น ดังนั้น "Square" จะไม่มีสถานะของตัวเองและจะได้รับสถานะจาก "Board" ผ่าน prop "value" แทน.

```jsx
function Square({value}) {
  return <button className="square">{value}</button>;
}
```

ณ ตอนนี้คุณควรจะเห็นกระดาน X-O ที่ยังว่างเปล่าอยู่:

![image](https://github.com/pok9/learn_react/assets/47868032/f871fe55-cb63-4e2a-9eb6-c6ed1f8ea5c5)

และโค้ดของคุณควรจะดูเหมือนแบบนี้:

+++โค้ดกับรูปและลองเล่นที่นี้+++

แต่ละช่องจะได้รับ prop ที่ชื่อว่า `value` ซึ่งจะเป็น `'X'`, `'O'`, หรือ `null` สำหรับช่องที่ยังว่างอยู่

ต่อไปคุณจำเป็นต้องเปลี่ยนสิ่งที่เกิดขึ้นเมื่อมีการคลิกที่ `Square` ใดๆ ขณะนี้ `Board` component เป็นผู้ดูแลเรื่องการเติมค่าลงในแต่ละช่อง คุณจำเป็นต้องสร้างวิธีให้ `Square` สามารถอัปเดตสถานะของ `Board` ได้ เนื่องจากสถานะเป็นสิ่งที่ส่วนตัวในแต่ละ component ที่กำหนดขึ้น จึงไม่สามารถอัปเดตสถานะของ `Board` ได้โดยตรงจาก `Square`

แทนที่จะเปลี่ยนสถานะของคอมโพเนนต์ Board โดยตรง คุณจะส่งฟังก์ชันลงไปยังคอมโพเนนต์ Square จากคอมโพเนนต์ Board และคอมโพเนนต์ Square จะเรียกฟังก์ชันนั้นเมื่อมีการคลิกที่ช่องตาราง (Square) คุณจะเริ่มต้นด้วยการสร้างฟังก์ชันที่คอมโพเนนต์ Square จะเรียกเมื่อถูกคลิก คุณจะเรียกฟังก์ชันนี้ว่า "onSquareClick".

```jsx
function Square({ value }) {
  return (
    <button className="square" onClick={onSquareClick}>
      {value}
    </button>
  );
}
```

ถัดไปคุณจะเพิ่มฟังก์ชัน `onSquareClick` เข้าไปใน props ของคอมโพเนนต์ `Square`:

```jsx
function Square({ value, onSquareClick }) {
  return (
    <button className="square" onClick={onSquareClick}>
      {value}
    </button>
  );
}
```
ตอนนี้คุณจะเชื่อมต่อ prop `onSquareClick` กับฟังก์ชันในคอมโพเนนต์ `Board` ที่คุณตั้งชื่อว่า `handleClick` การเชื่อมต่อ `onSquareClick` กับ `handleClick` คุณจะส่งฟังก์ชันไปยัง prop `onSquareClick` ของคอมโพเนนต์ `Square` ตัวแรก:

```jsx
export default function Board() {
  const [squares, setSquares] = useState(Array(9).fill(null));

  return (
    <>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={handleClick} />
        //...
  );
}
```

สุดท้ายเลย, คุณจะต้องนิยามฟังก์ชัน `handleClick` ภายในคอมโพเนนต์ Board เพื่อที่จะอัปเดตอาร์เรย์ `squares` ซึ่งเก็บสถานะของกระดานของคุณ:

```jsx
export default function Board() {
  const [squares, setSquares] = useState(Array(9).fill(null));

  function handleClick() {
    const nextSquares = squares.slice(); //ที่ทำแบบนี้เพราะจะไม่ทำการเปลี่ยนค่าของ state โดยตรง ซึ่งเป็นการกระทำที่ควรหลีกเลี่ยงใน React เนื่องจากการอัปเดต state โดยตรงอาจจะไม่ทำให้ component re-render และส่งผลกระทบกับการทำงานของแอปพลิเคชัน
    nextSquares[0] = "X";
    setSquares(nextSquares);
  }

  return (
    // ...
  )
}
```

ฟังก์ชัน `handleClick` จะสร้างสำเนาของอาร์เรย์ `squares` (`nextSquares`) ด้วยวิธีการ `slice()` ของ Array ใน JavaScript แล้วก็, `handleClick` จะอัปเดตอาร์เรย์ `nextSquares` เพื่อเพิ่ม `X` ลงไปที่ช่องแรก (ดัชนี `[0]`)

การเรียกฟังก์ชัน `setSquares` จะทำให้ React ทราบว่าสถานะของคอมโพเนนท์ได้เปลี่ยนแปลง นี่จะทำให้การเรนเดอร์ใหม่ของคอมโพเนนท์ที่ใช้สถานะ `squares` (คือ `Board`) รวมถึงคอมโพเนนท์ย่อยของมัน (คือ คอมโพเนนท์ `Square` ที่สร้างเป็นกระดาน) เกิดขึ้น

### **บันทึก**

JavaScript สนับสนุน [closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures) ซึ่งหมายความว่าฟังก์ชันภายใน (เช่น handleClick) สามารถเข้าถึงตัวแปรและฟังก์ชันที่ถูกกำหนดไว้ในฟังก์ชันภายนอก (เช่น Board) ฟังก์ชัน handleClick สามารถอ่านสถานะของ squares และเรียกใช้เมธอด setSquares เพราะทั้งสองอยู่ภายในฟังก์ชัน Board.

ตอนนี้คุณสามารถเพิ่ม 'X' ลงบนกระดานได้... แต่ก็เฉพาะที่ช่องมุมบนซ้ายเท่านั้น ฟังก์ชัน handleClick ของคุณถูกกำหนดค่าเป็นตัวเลขที่ค่าเฉพาะเจาะจงสำหรับช่องมุมบนซ้าย (0) หากเราต้องการให้ฟังก์ชัน handleClick สามารถอัปเดตช่องใดๆได้ เราจำเป็นต้องเพิ่มอาร์กิวเมนต์ i ให้กับฟังก์ชัน handleClick ซึ่งรับค่าดัชนีของช่องที่ต้องการอัปเดต

```jsx
export default function Board() {
  const [squares, setSquares] = useState(Array(9).fill(null));

  function handleClick(i) {
    const nextSquares = squares.slice();
    nextSquares[i] = "X";
    setSquares(nextSquares);
  }

  return (
    // ...
  )
}
```

ต่อไปนี้คุณต้องส่งตัวเลข `i` (ซึ่งเป็นตำแหน่งของช่องนั้นๆ) ไปให้ฟังก์ชัน `handleClick` นั่นเอง คุณอาจลองทำโดยการส่งค่าตรงๆเข้าไปที่ prop `onSquareClick` ของ `Square` โดยใช้ `handleClick(0)` อย่างนี้ใน JSX แต่คุณจะพบว่าวิธีนี้ไม่สามารถทำงานได้เลย

```jsx
<Square value={squares[0]} onSquareClick={handleClick(0)} />
```

สาเหตุที่วิธีนี้ไม่สามารถทำงานได้คือ การที่คุณเรียก `handleClick(0)` จะเป็นส่วนหนึ่งของกระบวนการแสดงผลของคอมโพเนนต์ Board แต่เพราะ `handleClick(0)` มีการเปลี่ยนแปลงสถานะของคอมโพเนนต์ Board ผ่าน `setSquares` ดังนั้นคอมโพเนนต์ Board ของคุณจะถูกแสดงผลใหม่อีกครั้ง ซึ่งส่งผลให้มีการเรียก `handleClick(0)` อีกครั้ง ทำให้เกิดการวนซ้ำไปเรื่อยๆ

<img width="70%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/9cb6c195-1fb2-4096-b192-a69cc6b208e3">

ทำไมปัญหานี้ถึงไม่เกิดขึ้นในตอนก่อนหน้า?

"เมื่อคุณส่ง `onSquareClick={handleClick}` ลงไปในครั้งที่แล้ว คุณแค่ส่งฟังก์ชัน `handleClick` เป็น prop ไม่ได้เรียกใช้มันทันที! แต่ครั้งนี้คุณเรียกใช้ฟังก์ชันนั้นทันที — สังเกตุว่ามีวงเล็บใน `handleClick(0)` — ซึ่งทำให้มันทำงานก่อนเวลา. คุณไม่ต้องการให้ `handleClick` ทำงานจนกว่าผู้ใช้จะคลิก!"

"คุณสามารถแก้ไขได้โดยการสร้างฟังก์ชัน เช่น `handleFirstSquareClick` ที่เรียกใช้ `handleClick(0)`, ฟังก์ชัน `handleSecondSquareClick` ที่เรียกใช้ `handleClick(1)`, และอื่น ๆ ต่อไป คุณจะส่ง (ไม่ใช่เรียก) ฟังก์ชันเหล่านี้ลงเป็น props เช่น `onSquareClick={handleFirstSquareClick}` นี่จะช่วยแก้ไขปัญหาของการวนซ้ำอย่างไม่สิ้นสุดนี้"

"แต่การกำหนดฟังก์ชันเป็นจำนวนเก้าฟังก์ชันและการตั้งชื่อแต่ละฟังก์ชันนั้นมันจะซับซ้อนมากเกินไป แทนที่จะทำแบบนั้น มาลองทำแบบนี้ดีกว่า:"

```jsx
export default function Board() {
  // ...
  return (
    <>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
        // ...
  );
}
```
โปรดสังเกตว่ามีการใช้ syntax ใหม่คือ `() =>` ที่นี่, `() => handleClick(0)` คือ arrow function, ซึ่งเป็นวิธีที่สั้นกว่าในการกำหนดฟังก์ชัน เมื่อมีการคลิกที่ช่องทางนี้ คำสั่งที่อยู่หลังเครื่องหมาย `=>` หรือ "ลูกศร" จะถูกทำงาน โดยที่จะเรียกฟังก์ชัน `handleClick(0)`.

ตอนนี้คุณจำเป็นต้องอัปเดต 8 ช่องที่เหลือให้เรียกฟังก์ชัน `handleClick` ผ่าน arrow functions ที่คุณส่งไป โปรดตรวจสอบว่าพารามิเตอร์ที่ใช้ในการเรียกฟังก์ชัน `handleClick` ของแต่ละช่องจะตรงกับดัชนี (index) ของช่องนั้นๆ อย่างถูกต้อง

```jsx
export default function Board() {
  // ...
  return (
    <>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
        <Square value={squares[1]} onSquareClick={() => handleClick(1)} />
        <Square value={squares[2]} onSquareClick={() => handleClick(2)} />
      </div>
      <div className="board-row">
        <Square value={squares[3]} onSquareClick={() => handleClick(3)} />
        <Square value={squares[4]} onSquareClick={() => handleClick(4)} />
        <Square value={squares[5]} onSquareClick={() => handleClick(5)} />
      </div>
      <div className="board-row">
        <Square value={squares[6]} onSquareClick={() => handleClick(6)} />
        <Square value={squares[7]} onSquareClick={() => handleClick(7)} />
        <Square value={squares[8]} onSquareClick={() => handleClick(8)} />
      </div>
    </>
  );
};
```

ตอนนี้คุณสามารถเพิ่ม 'X' ลงในช่องใด ๆ บนกระดานได้โดยการคลิกที่ช่องเหล่านั้น

![tictac-adding-x-s](https://github.com/pok9/learn_react/assets/47868032/d813a99f-e16e-4ee2-b91c-b5362489d565)

แต่คราวนี้การจัดการสถานะทั้งหมดจะถูกดำเนินการโดยคอมโพเนนต์ Board ทั้งหมดนั่นเอง!

นี่คือรูปแบบที่โค้ดของคุณควรจะมีลักษณะเป็นแบบนี้:

<table>
  <tr>
   <td width="50%">

```jsx
import { useState } from 'react';

function Square({ value, onSquareClick }) {
  return (
    <button className="square" onClick={onSquareClick}>
      {value}
    </button>
  );
}

export default function Board() {
  const [squares, setSquares] = useState(Array(9).fill(null));

  function handleClick(i) {
    const nextSquares = squares.slice();
    nextSquares[i] = 'X';
    setSquares(nextSquares);
  }

  return (
    <>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
        <Square value={squares[1]} onSquareClick={() => handleClick(1)} />
        <Square value={squares[2]} onSquareClick={() => handleClick(2)} />
      </div>
      <div className="board-row">
        <Square value={squares[3]} onSquareClick={() => handleClick(3)} />
        <Square value={squares[4]} onSquareClick={() => handleClick(4)} />
        <Square value={squares[5]} onSquareClick={() => handleClick(5)} />
      </div>
      <div className="board-row">
        <Square value={squares[6]} onSquareClick={() => handleClick(6)} />
        <Square value={squares[7]} onSquareClick={() => handleClick(7)} />
        <Square value={squares[8]} onSquareClick={() => handleClick(8)} />
      </div>
    </>
  );
}

```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/5b54dbc6-2496-46ba-8c3f-3d53ca9e00af">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/3u692g?file=%2FApp.js&utm_medium=sandpack)

ตอนนี้การจัดการสถานะของแอพพลิเคชันมีอยู่ในคอมโพเนนต์ `Board` แล้ว ทำให้คอมโพเนนต์แม่ คือ `Board` สามารถส่ง props ลงไปยังคอมโพเนนต์ลูก คือ `Square` ให้แสดงผลอย่างถูกต้อง และเมื่อมีการคลิกที่ `Square` คอมโพเนนต์ลูก คือ `Square` จะร้องขอให้คอมโพเนนต์แม่ คือ `Board` อัปเดตสถานะของบอร์ด และเมื่อสถานะของ `Board` เปลี่ยนแปลง ทั้งคอมโพเนนต์ `Board` และทุกคอมโพเนนต์ลูก `Square` จะทำการเรนเดอร์ใหม่อัตโนมัติ การรักษาสถานะของทุกช่องในคอมโพเนนต์ `Board` จะช่วยให้สามารถตรวจสอบผู้ชนะในอนาคตได้

มาทบทวนกันเรื่องที่เกิดขึ้นเมื่อผู้ใช้คลิกที่ช่องบนซ้ายสุดบนบอร์ดเพื่อเพิ่ม `X` ลงไป:

1. ตอนที่คุณคลิกที่ช่องที่อยู่บนสุดของกระดานซ้ายมือ ฟังก์ชันที่กำหนดให้กับปุ่มนั้น จะถูกทำงาน ฟังก์ชันนี้ได้รับมาจาก prop ที่ชื่อว่า `onClick` ซึ่งอยู่ในคอมโพเนนต์ `Square`. คอมโพเนนต์ Square ได้รับฟังก์ชันนี้ผ่าน prop ที่ชื่อว่า `onSquareClick` จากคอมโพเนนต์ `Board`. ส่วนคอมโพเนนต์ `Board` นั้น ได้กำหนดฟังก์ชันนี้ในส่วนของ JSX และเมื่อมีการคลิก เราจะเรียกฟังก์ชันที่ชื่อว่า `handleClick` พร้อมส่งค่า `0` เป็นพารามิเตอร์ แทนการกำหนดว่าเราจะเปลี่ยนค่าที่ตำแหน่งใดในกระดาน.
2. ฟังก์ชัน `handleClick` ใช้อาร์กิวเมนต์ (`0`) เพื่ออัปเดตองค์ประกอบตัวแรกของอาร์เรย์ `squares` จาก `null` เป็น `X`.
3. สถานะของอาร์เรย์ `squares` ในคอมโพเนนต์ `Board` ได้รับการอัปเดต ทำให้คอมโพเนนต์ `Board` และลูกของมันทั้งหมดถูกเรนเดอร์ใหม่ นี่ทำให้ prop ที่ชื่อว่า `value` ของคอมโพเนนต์ `Square` ที่มีดัชนีเท่ากับ `0` เปลี่ยนจาก `null` เป็น `X`.

ในที่สุด ผู้ใช้จะเห็นว่าช่องที่อยู่ด้านบนซ้ายของกระดานเปลี่ยนจากว่างเปล่าเป็นมี 'X' อยู่หลังจากที่ผู้ใช้คลิกที่ช่องนั้น

### **บันทึก**

เอลิเมนต์ `<button>` ในโครงสร้างของเว็บ (DOM) มีความหมายพิเศษกับ React เมื่อเราใช้คุณสมบัติ `onClick` กับมัน เพราะมันเป็นส่วนประกอบที่มีอยู่แล้วในตัว React แต่สำหรับส่วนประกอบที่เราสร้างขึ้นเอง เช่น `Square`, คุณสามารถตั้งชื่อสำหรับ prop `onSquareClick` หรือฟังก์ชัน `handleClick` ของ `Board` ได้ตามที่คุณชอบ แล้วโค้ดของคุณก็จะทำงานเหมือนเดิม

ใน React, มีแนวทางที่แนะนำให้ใช้ชื่อของ props ที่แสดงถึงเหตุการณ์ต่างๆ ในรูปแบบ "onSomething" และใช้ชื่อฟังก์ชันที่จัดการเหตุการณ์เหล่านั้นในรูปแบบ "handleSomething". นี่คือทำไมเราถึงใช้ชื่อ onSquareClick สำหรับ prop ใน Square และ handleClick สำหรับฟังก์ชันใน Board.

## ทำไมการเปลี่ยนแปลงไม่ได้จึงมีความสำคัญ

ในฟังก์ชัน `handleClick`, คุณเรียกใช้ `.slice()` เพื่อสร้างสำเนาของอาร์เรย์ `squares` แทนการแก้ไขอาร์เรย์ที่มีอยู่เดิม คำถามคือทำไมเราถึงทำแบบนี้ ตอบคือเพื่อสนับสนุนคุณสมบัติ "immutability" หรือ "ความไม่เปลี่ยนแปลง" ซึ่งเป็นหนึ่งในความสำคัญที่ควรรู้เข้าใจในการเรียนรู้การเขียนโปรแกรม

ความไม่เปลี่ยนแปลงนี้หมายถึงว่า เมื่อคุณต้องการแก้ไขค่าในโครงสร้างข้อมูลที่มีอยู่แล้ว (เช่น อาร์เรย์หรือวัตถุ) คุณไม่ควรที่จะแก้ไขโดยตรง แต่ควรจะสร้างสำเนาใหม่ที่มีการเปลี่ยนแปลงดังกล่าวแทน

การใช้แนวคิดนี้มีหลายประโยชน์ เช่น ทำให้โค้ดเข้าใจและตรวจสอบได้ง่ายขึ้น, ช่วยป้องกันข้อผิดพลาด, และทำให้เราสามารถทำงานร่วมกับ React และไลบรารีอื่น ๆ ที่ใช้มุมมอง "reactive" ได้มากขึ้น

โดยทั่วไปมีวิธีการสองแบบในการเปลี่ยนแปลงข้อมูล วิธีที่หนึ่งคือการก่อให้เกิดการเปลี่ยนแปลงข้อมูลโดยการแก้ไขค่าของข้อมูลโดยตรง และวิธีที่สองคือการแทนที่ข้อมูลด้วยสำเนาใหม่ที่มีการเปลี่ยนแปลงที่ต้องการ ถ้าคุณเลือกที่จะเปลี่ยนแปลงอาร์เรย์ `squares` โดยตรง การทำงานจะเป็นไปดังนี้:

```jsx
const squares = [null, null, null, null, null, null, null, null, null];
squares[0] = 'X';
// ตอนนี้ `squares` คือ ["X", null, null, null, null, null, null, null, null];
```

และต่อไปนี้คือตัวอย่างของการเปลี่ยนแปลงข้อมูลโดยไม่ทำการแก้ไข (mutate) อาร์เรย์ `squares` โดยตรง:

```jsx
const squares = [null, null, null, null, null, null, null, null, null];
const nextSquares = ['X', null, null, null, null, null, null, null, null];
// แทนที่เราจะเปลี่ยนข้อมูลที่เก็บอยู่ใน squares เราจึงสร้างอาร์เรย์ใหม่เรียกว่า nextSquares 
// และเปลี่ยนค่าที่ต้องการใน nextSquares ทำให้ squares ยังคงเดิมและไม่ถูกเปลี่ยนแปลง.
```

ผลลัพธ์ของการทำงานนั้นเหมือนกัน แต่ในกรณีที่เราไม่ทำการเปลี่ยนแปลงข้อมูลเบื้องต้น (หรือเราเรียกว่า "mutate") โดยตรงนั้น จะทำให้เราได้รับหลายประโยชน์ ต่อไปเราจะมาดูกันว่าประโยชน์เหล่านั้นคืออะไรบ้าง.

ความไม่เปลี่ยนแปลง (Immutability) คือคุณสมบัติที่ทำให้ข้อมูลภายในโครงสร้างข้อมูลไม่ถูกเปลี่ยนแปลงหลังจากถูกสร้างขึ้นมาแล้ว ในการเขียนโปรแกรม, การปฏิบัติตามหลักความไม่เปลี่ยนแปลงนี้จะทำให้โค้ดง่ายต่อการเข้าใจและจัดการ

จากตัวอย่างในบทเรียนนี้, พวกเราจะสร้างฟีเจอร์ที่ชื่อว่า "การเดินเวลากลับ" ที่ทำให้เราสามารถดูประวัติการเล่นและ"กระโดดกลับ" ไปยังการเดินหมากที่เกิดขึ้นในอดีตได้ ฟีเจอร์นี้เป็นตัวอย่างของการใช้ความไม่เปลี่ยนแปลง (Immutability) โดยที่เราสามารถเก็บประวัติการเล่นไว้และนำมาใช้ใหม่ได้ในภายหลัง

นอกจากนี้, ความไม่เปลี่ยนแปลงยังมีประโยชน์ในการทำและยกเลิกการดำเนินการบางอย่างในแอปพลิเคชัน การไม่ไปแก้ไขข้อมูลโดยตรงทำให้เราสามารถรักษาเวอร์ชันก่อนหน้าของข้อมูลไว้ และนำมาใช้ใหม่ได้ในภายหลัง.

ยังมีข้อดีอีกหนึ่งของการรักษาความคงที่ในข้อมูล (Immutability) โดยปกติแล้ว, เมื่อคอมโพเนนต์แม่มีการเปลี่ยนแปลงสถานะ, คอมโพเนนต์ลูกทั้งหมดจะถูกเรนเดอร์ใหม่โดยอัตโนมัติ ซึ่งยังรวมถึงคอมโพเนนต์ลูกที่ไม่ได้เกี่ยวข้องกับการเปลี่ยนแปลงที่เกิดขึ้น

ถึ่งแม้ว่าการเรนเดอร์ใหม่นี้ไม่สามารถรับรู้ได้โดยตรงจากผู้ใช้งาน (คุณไม่ควรพยายามหลีกเลี่ยงมันอย่างมาก!) แต่บางครั้งคุณอาจต้องการหลีกเลี่ยงการเรนเดอร์ส่วนใดส่วนหนึ่งของเว็บที่แน่นอนว่าไม่ได้ถูกเปลี่ยนแปลง, เพื่อเพิ่มประสิทธิภาพให้กับเว็บของคุณ

การรักษาความคงที่ของข้อมูล (Immutability) ทำให้เราสามารถเปรียบเทียบว่าข้อมูลเปลี่ยนแปลงหรือไม่ได้อย่างง่ายและรวดเร็ว คุณสามารถศึกษาเพิ่มเติมเกี่ยวกับวิธีการที่ React เลือกว่าจะเรนเดอร์คอมโพเนนต์ใหม่เมื่อไหร่ในหน้าอ้างอิงของ [`memo API`](https://react.dev/reference/react/memo)  ของ React ได้ครับ.

## ผลัดกัน

ตอนนี้ถึงเวลาแก้ไขข้อบกพร่องที่สำคัญในเกมเอ็กซ์โอนี้: ไม่สามารถวางสัญลักษณ์ "O" บนกระดานได้

ในบอร์ดคอมโพเนนต์เราจะเพิ่มส่วนของ state โดยเราจะตั้งค่าการเล่นครั้งแรกให้เป็น "X" โดยค่าเริ่มต้น นั่นคือเราจะเพิ่มตัวแปร state ในคอมโพเนนต์ Board เพื่อเก็บค่า "xIsNext" ซึ่งจะบอกว่าเป็นการเล่นต่อไปของ "X" หรือไม่

```jsx
function Board() {
  const [xIsNext, setXIsNext] = useState(true);
  const [squares, setSquares] = useState(Array(9).fill(null));

  // ...
}
```

เมื่อผู้เล่นเคลื่อนที่แล้ว ค่า `xIsNext` (ตัวแปรประเภท boolean) จะถูกสลับเพื่อกำหนดผู้เล่นถัดไปที่จะเล่น และสถานะของเกมจะถูกบันทึกไว้ คุณจะอัปเดตฟังก์ชัน `handleClick` ในคอมโพเนนต์ `Board` เพื่อสลับค่าของ `xIsNext`

```jsx
export default function Board() {
  const [xIsNext, setXIsNext] = useState(true);
  const [squares, setSquares] = useState(Array(9).fill(null));

  function handleClick(i) {
    const nextSquares = squares.slice();
    if (xIsNext) {
      nextSquares[i] = "X";
    } else {
      nextSquares[i] = "O";
    }
    setSquares(nextSquares);
    setXIsNext(!xIsNext);
  }

  return (
    //...
  );
}
```

ตอนนี้เมื่อคลิกที่ช่องต่างๆ จะเปลี่ยนกลับและสลับระหว่างตัวอักษร `X` และ `O` ตามที่ควรจะเป็น!

แต่รอดูสักนิดนะ มีปัญหาเกิดขึ้น ลองคลิกที่ช่องเดียวกันหลายครั้งดูสิ:

![o-replaces-x](https://github.com/pok9/learn_react/assets/47868032/35cbcf9f-2f3c-445c-8d22-cadb6f93b876)

เมื่อคลิกที่ช่องตารางเดียวกันหลายครั้ง จะเกิดการเขียนทับ `X` ด้วย `O`! ในขณะที่สิ่งนี้อาจเพิ่มความสนุกสนานให้กับเกม แต่ในขณะนี้เราจะยึดตามกฎเดิมไว้ก่อน

เมื่อคุณคลิกที่ช่องตารางเพื่อเพิ่มเครื่องหมาย X หรือ O บนกระดาน คุณจะตรวจสอบก่อนว่าช่องตารางนั้นมีเครื่องหมาย X หรือ O อยู่แล้วหรือไม่ หากช่องตารางนั้นถูกกรอกไปแล้ว คุณจะหยุดการทำงานของฟังก์ชัน handleClick และไม่ทำการอัปเดตสถานะของกระดาน โดยคืนค่าเพื่อออกจากฟังก์ชันก่อนที่จะดำเนินการต่อ

```jsx
function handleClick(i) {
  if (squares[i]) {
    return;
  }
  const nextSquares = squares.slice();
  //...
}
```

ตอนนี้คุณสามารถเพิ่มเครื่องหมาย X หรือ O เฉพาะในช่องตารางที่ว่างเท่านั้น! นี่คือโค้ดที่คุณควรมีในจุดนี้:

<table>
  <tr>
   <td width="50%">

```jsx
import { useState } from 'react';

function Square({value, onSquareClick}) {
  return (
    <button className="square" onClick={onSquareClick}>
      {value}
    </button>
  );
}

export default function Board() {
  const [xIsNext, setXIsNext] = useState(true);
  const [squares, setSquares] = useState(Array(9).fill(null));

  function handleClick(i) {
    if (squares[i]) {
      return;
    }
    const nextSquares = squares.slice();
    if (xIsNext) {
      nextSquares[i] = 'X';
    } else {
      nextSquares[i] = 'O';
    }
    setSquares(nextSquares);
    setXIsNext(!xIsNext);
  }

  return (
    <>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
        <Square value={squares[1]} onSquareClick={() => handleClick(1)} />
        <Square value={squares[2]} onSquareClick={() => handleClick(2)} />
      </div>
      <div className="board-row">
        <Square value={squares[3]} onSquareClick={() => handleClick(3)} />
        <Square value={squares[4]} onSquareClick={() => handleClick(4)} />
        <Square value={squares[5]} onSquareClick={() => handleClick(5)} />
      </div>
      <div className="board-row">
        <Square value={squares[6]} onSquareClick={() => handleClick(6)} />
        <Square value={squares[7]} onSquareClick={() => handleClick(7)} />
        <Square value={squares[8]} onSquareClick={() => handleClick(8)} />
      </div>
    </>
  );
}

```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/393f108a-feec-460f-821b-09f366ce9a70">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/zn8v80?file=%2FApp.js&utm_medium=sandpack)

## ประกาศผู้ชนะ

ตอนนี้ที่ผู้เล่นสามารถสลับตากันได้แล้ว คุณต้องการแสดงผลเมื่อเกมถูกชนะหรือไม่มีช่องว่างให้เล่นต่อได้อีก ในการทำเช่นนี้ คุณจะเพิ่มฟังก์ชันช่วยที่ชื่อว่า `calculateWinner` ที่รับอาร์เรย์ของช่องทั้ง 9 ตำแหน่งเข้ามา และตรวจสอบว่ามีผู้ชนะหรือไม่ และคืนค่า `X`, `O`, หรือ `null` ตามเหมาะสม ไม่ต้องกังวลเกี่ยวกับฟังก์ชัน `calculateWinner มากนัก เนื่องจากฟังก์ชันนี้ไม่ได้เฉพาะเจาะจงกับ React:

```jsx
export default function Board() {
  //...
}

function calculateWinner(squares) {
  const lines = [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
    [0, 4, 8],
    [2, 4, 6]
  ];
  for (let i = 0; i < lines.length; i++) {
    const [a, b, c] = lines[i];
    if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
      return squares[a];
    }
  }
  return null;
}
```

### **บันทึก**

ไม่ว่าคุณจะกำหนดฟังก์ชัน `calculateWinner` ก่อนหรือหลัง `Board` ก็ไม่มีผลต่อการทำงานของโปรแกรม แต่ในที่นี้เราจะย้าย calculateWinner ไปที่ส่วนท้ายของโค้ดเพื่อให้คุณไม่ต้องเลื่อนหน้าจอขึ้นมาเพื่อดูโค้ดของ Board ทุกครั้งที่คุณแก้ไข:

ในฟังก์ชัน `handleClick` ของคอมโพเนนต์ `Board` คุณจะเรียกใช้ฟังก์ชัน `calculateWinner(squares)` เพื่อตรวจสอบว่าผู้เล่นได้ชนะหรือไม่ คุณจะทำการตรวจสอบนี้พร้อมกับการตรวจสอบว่าผู้ใช้คลิกที่ช่องที่มี `X` หรือ `O` ได้แล้วหรือยัง โดยเราต้องการให้คืนค่าทันทีในทั้งสองกรณี:

```jsx
function handleClick(i) {
  if (squares[i] || calculateWinner(squares)) {
    return;
  }
  const nextSquares = squares.slice();
  //...
}
```

เพื่อแจ้งให้ผู้เล่นทราบเมื่อเกมสิ้นสุดลง คุณสามารถแสดงข้อความเช่น "ผู้ชนะ: X" หรือ "ผู้ชนะ: O" บนหน้าต่างเกมได้ ในการทำนี้ คุณจะเพิ่มส่วน`สถานะ`ลงในคอมโพเนนต์ `Board` สถานะนี้จะแสดงผู้ชนะหากเกมสิ้นสุดลง และหากเกมยังไม่จบ คุณจะแสดงผู้เล่นคนต่อไปได้:

```jsx
export default function Board() {
  // ...
  const winner = calculateWinner(squares);
  let status;
  if (winner) {
    status = "Winner: " + winner;
  } else {
    status = "Next player: " + (xIsNext ? "X" : "O");
  }

  return (
    <>
      <div className="status">{status}</div>
      <div className="board-row">
        // ...
  )
}
```

ยินดีด้วย! ตอนนี้คุณมีเกม X-O ที่ใช้งานได้ และคุณเพิ่งได้เรียนรู้พื้นฐานของ React ด้วย ดังนั้นคุณคือผู้ชนะที่แท้จริงที่นี่  โค้ดที่ถูกต้องจะมีลักษณะดังนี้:

<table>
  <tr>
   <td width="50%">

```jsx
import { useState } from 'react';

function Square({value, onSquareClick}) {
  return (
    <button className="square" onClick={onSquareClick}>
      {value}
    </button>
  );
}

export default function Board() {
  const [xIsNext, setXIsNext] = useState(true);
  const [squares, setSquares] = useState(Array(9).fill(null));

  function handleClick(i) {
    if (calculateWinner(squares) || squares[i]) {
      return;
    }
    const nextSquares = squares.slice();
    if (xIsNext) {
      nextSquares[i] = 'X';
    } else {
      nextSquares[i] = 'O';
    }
    setSquares(nextSquares);
    setXIsNext(!xIsNext);
  }

  const winner = calculateWinner(squares);
  let status;
  if (winner) {
    status = 'Winner: ' + winner;
  } else {
    status = 'Next player: ' + (xIsNext ? 'X' : 'O');
  }

  return (
    <>
      <div className="status">{status}</div>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
        <Square value={squares[1]} onSquareClick={() => handleClick(1)} />
        <Square value={squares[2]} onSquareClick={() => handleClick(2)} />
      </div>
      <div className="board-row">
        <Square value={squares[3]} onSquareClick={() => handleClick(3)} />
        <Square value={squares[4]} onSquareClick={() => handleClick(4)} />
        <Square value={squares[5]} onSquareClick={() => handleClick(5)} />
      </div>
      <div className="board-row">
        <Square value={squares[6]} onSquareClick={() => handleClick(6)} />
        <Square value={squares[7]} onSquareClick={() => handleClick(7)} />
        <Square value={squares[8]} onSquareClick={() => handleClick(8)} />
      </div>
    </>
  );
}

function calculateWinner(squares) {
  const lines = [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
    [0, 4, 8],
    [2, 4, 6],
  ];
  for (let i = 0; i < lines.length; i++) {
    const [a, b, c] = lines[i];
    if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
      return squares[a];
    }
  }
  return null;
}
```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/68b1c305-fd8a-426b-bbff-4540d6b94fe4">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/wxdz6z?file=%2FApp.js&utm_medium=sandpack)

# เพิ่มฟีเจอร์ "Time Travel"

ในแบบฝึกหัดสุดท้าย เรามาทำให้ "ย้อนเวลากลับไป" ไปสู่การเคลื่อนไหวก่อนหน้าในเกมกันเถอะ

## จัดเก็บประวัติการเล่น

หากคุณทำการเปลี่ยนแปลงข้อมูลในอาร์เรย์ `squares` โดยการเปลี่ยนค่าโดยตรง การสร้างฟีเจอร์การย้อนเวลา (time travel) จะเป็นเรื่องที่ยากมากในการดำเนินการ

แต่ในกรณีนี้คุณใช้ฟังก์ชัน `slice()` เพื่อสร้างสำเนาของอาร์เรย์ `squares` หลังจากทุกครั้งที่มีการทำรายการเพื่อเลือกตำแหน่งใหม่ และคุณจัดการกับอาร์เรย์นี้โดยไม่เปลี่ยนแปลงข้อมูลโดยตรง (immutable) นี้จะช่วยให้คุณสามารถเก็บรายการของอาร์เรย์ `squares` ในแต่ละรอบการเล่นที่ผ่านมาได้ และคุณสามารถนำรายการเหล่านี้มาใช้งานเพื่อย้อนกลับหรือเล่นต่อไปตามต้องการ

คุณจะเก็บข้อมูลอาร์เรย์ `squares` ในรอบที่ผ่านมาในอาร์เรย์อื่นที่ชื่อว่า `history` ซึ่งคุณจะเก็บเป็นตัวแปรสถานะใหม่

อาร์เรย์ `history` แสดงรายการสถานะของกระดานทั้งหมดตั้งแต่การเล่นครั้งแรกจนถึงการเล่นครั้งสุดท้าย และมีโครงสร้างดังนี้:

```jsx
[
  // ก่อนการเล่นครั้งแรก
  [null, null, null, null, null, null, null, null, null],
  // หลังการเล่นครั้งแรก
  [null, null, null, null, 'X', null, null, null, null],
  // หลังการเล่นครั้งที่สอง
  [null, null, null, null, 'X', null, null, null, 'O'],
  // ...
]
```

## ยก state ขึ้นไปอีกครั้ง

เราจะเขียนคอมโพเนนต์ชั้นบนระดับสูงใหม่ที่ชื่อว่า `Game` เพื่อแสดงรายการของการเคลื่อนไหวที่ผ่านมาในเกม นี่คือส่วนที่เราจะเก็บสถานะประวัติการเล่นทั้งหมดซึ่งเราเรียกว่า `history`

เพื่อที่จะลบ `state` ของช่องตาราง `(squares)` ออกจากคอมโพเนนต์ลูก `Board` และยก `state` ขึ้นไปยังคอมโพเนนต์สูงสุด Game เราจะทำการสร้างตัวแปร `history` ในคอมโพเนนต์ `Game` เพื่อเก็บประวัติการเล่นทั้งหมดในรูปแบบของอาร์เรย์ ดังนั้นเราจะนำตัวแปร history นี้มาเป็นตัวกำหนดสถานะ (state) ในคอมโพเนนต์ `Game`

การยก `state` ขึ้นไปใน `Game` จะทำให้ `Game` มีควบคุมและการควบคุมเกี่ยวกับข้อมูลในช่องตาราง `(squares)` โดย Game สามารถสั่งให้ `Board` แสดงผลการเล่นก่อนหน้าจากประวัติการเล่นที่ถูกเก็บไว้ใน `history` ได้

เริ่มต้นด้วยการเพิ่มคอมโพเนนต์ `Game` และกำหนดให้เป็น `export default` โดยให้คอมโพเนนต์นี้แสดงผลคอมโพเนนต์ `Board` พร้อมกับบางส่วนของ markup ดังนี้:

```jsx
function Board() {
  // ...
}

export default function Game() {
  return (
    <div className="game">
      <div className="game-board">
        <Board />
      </div>
      <div className="game-info">
        <ol>{/* ที่นี่จะเป็นส่วนของประวัติการเล่น */}</ol>
      </div>
    </div>
  );
}
```

โปรดทราบว่าคุณกำลังลบคำสั่ง "export default" ที่อยู่ก่อนการประกาศฟังก์ชัน "Board()" และเพิ่มคำสั่ง "export default" ที่อยู่ก่อนการประกาศฟังก์ชัน "Game()" นี้ การทำเช่นนี้จะแสดงให้เห็นว่าไฟล์ index.js ใช้คอมโพเนนต์ "Game" เป็นคอมโพเนนต์หลักแทนคอมโพเนนต์ "Board" นอกจากนี้ มีการเพิ่มตัวองค์ประกอบ div เพิ่มเติมในคอมโพเนนต์ "Game" เพื่อเตรียมพื้นที่สำหรับข้อมูลเกมที่คุณจะเพิ่มลงในบอร์ดในภายหลัง

ในส่วนของคอมโพเนนต์ "Game" ให้เพิ่มสถานะเพื่อติดตามผู้เล่นคนถัดไป และประวัติการเล่น:

```jsx
export default function Game() {
  const [xIsNext, setXIsNext] = useState(true);
  const [history, setHistory] = useState([Array(9).fill(null)]);
  // ...
```

`[Array(9).fill(null)]` คือการสร้างอาร์เรย์ใหม่ที่มี 9 ตำแหน่ง โดยทุกตำแหน่งถูกเติมด้วยค่า `null`. แต่เนื่องจากการสร้างอาร์เรย์นี้เราได้ทำในวงเล็บสี่เหลี่ยม [] ทำให้เราได้อาร์เรย์ใหม่ที่มีสมาชิกเพียงหนึ่งรายการ และสมาชิกรายการนั้นคืออาร์เรย์ที่มีค่า null 9 ตัวที่เราสร้างขึ้นมาในขั้นตอนแรก ดังนั้นอาร์เรย์ทั้งหมดนี้จึงมีลักษณะเป็นอาร์เรย์ภายในอาร์เรย์ หรือที่เรียกว่า 2 มิติ

สำหรับการแสดงผลช่องสี่เหลี่ยมสำหรับการเดินของครั้งนี้ คุณจะต้องอ่านอาร์เรย์ squares ล่าสุดจากประวัติ คุณไม่จำเป็นต้องใช้ useState สำหรับสิ่งนี้—คุณมีข้อมูลเพียงพอแล้วในการคำนวณมันระหว่างการแสดงผล

```jsx
export default function Game() {
  const [xIsNext, setXIsNext] = useState(true);
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const currentSquares = history[history.length - 1];
  // ...
```

ถัดไป, สร้างฟังก์ชัน `handlePlay` ภายในคอมโพเนนต์ `Game` ซึ่งจะถูกเรียกใช้งานโดยคอมโพเนนต์ `Board` เพื่ออัปเดตเกม นำ `xIsNext`, `currentSquares` และ `handlePlay` ไปใส่เป็น props ให้กับคอมโพเนนต์ `Board`.

```jsx
export default function Game() {
  const [xIsNext, setXIsNext] = useState(true);
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const currentSquares = history[history.length - 1];

  function handlePlay(nextSquares) {
    // TODO
  }

  return (
    <div className="game">
      <div className="game-board">
        <Board xIsNext={xIsNext} squares={currentSquares} onPlay={handlePlay} />
        //...
  )
}
```

เราจะทำการปรับคอมโพเนนต์ Board ให้ได้รับควบคุมอย่างสมบูรณ์จาก props ที่มันได้รับ ดังนั้น เราจะแก้ไขคอมโพเนนต์ Board ให้รับสาม props ได้แก่ xIsNext, squares และฟังก์ชัน onPlay ใหม่ ฟังก์ชัน onPlay นี้จะถูกเรียกใช้โดยคอมโพเนนต์ Board เพื่อส่งอาร์เรย์ squares ที่ได้รับการอัปเดตหลังจากผู้เล่นทำการเดิน ส่วนสองบรรทัดแรกในฟังก์ชัน Board ที่เรียกใช้ useState นั้น ควรถูกลบออกไป

```jsx
function Board({ xIsNext, squares, onPlay }) {
  function handleClick(i) {
    //...
  }
  // ...
}
```

ตอนนี้แทนที่การเรียกใช้ `setSquares` และ `setXIsNext` ในฟังก์ชัน `handleClick` ในคอมโพเนนต์ `Board` ด้วยการเรียกฟังก์ชัน `onPlay` ใหม่เพียงครั้งเดียว ทำให้คอมโพเนนต์ `Game` สามารถอัปเดตคอมโพเนนต์ `Board` เมื่อผู้ใช้คลิกบนช่องสี่เหลี่ยม

```jsx
function Board({ xIsNext, squares, onPlay }) {
  function handleClick(i) {
    if (calculateWinner(squares) || squares[i]) {
      return;
    }
    const nextSquares = squares.slice();
    if (xIsNext) {
      nextSquares[i] = "X";
    } else {
      nextSquares[i] = "O";
    }
    onPlay(nextSquares);
  }
  //...
}
```

คอมโพเนนต์ `Board` ได้รับการควบคุมอย่างสมบูรณ์โดย props ที่ถูกส่งไปโดยคอมโพเนนต์ `Game` คุณจำเป็นต้องสร้างฟังก์ชัน `handlePlay` ในคอมโพเนนต์ `Game` เพื่อให้เกมสามารถทำงานได้อีกครั้ง

`handlePlay` ควรทำอะไรเมื่อถูกเรียกใช้งาน? จำไว้ว่า Board เคยเรียก `setSquares` พร้อมกับอาร์เรย์ที่ได้รับการอัปเดต; แต่ตอนนี้มันส่งอาร์เรย์ `squares` ที่ได้รับการอัปเดตไปยัง `onPlay`.

ฟังก์ชัน `handlePlay` จำเป็นต้องอัปเดตสถานะของ `Game` เพื่อทำการเรนเดอร์ใหม่ แต่คุณไม่มีฟังก์ชัน `setSquares` ที่คุณสามารถเรียกใช้ได้เพราะคุณใช้ตัวแปรสถานะ `history` เพื่อเก็บข้อมูลนี้ คุณต้องการอัปเดต `history` โดยการเพิ่มอาร์เรย์ `squares` ที่ได้รับการอัปเดตเป็นรายการประวัติใหม่ คุณยังต้องการสลับ `xIsNext` เช่นเดียวกับที่ Board ทำ:

```jsx
export default function Game() {
  //...
  function handlePlay(nextSquares) {
    setHistory([...history, nextSquares]);
    setXIsNext(!xIsNext);
  }
  //...
}
```

`[...history, nextSquares]` คือคำสั่งที่ใช้สร้างอาร์เรย์ใหม่โดยรวมทุกรายการที่มีอยู่ใน `history` แล้วตามด้วย `nextSquares` ต่อท้าย. [สัญลักษณ์ "..."](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) ที่ใช้กับ `history` คือการเอาทุกรายการที่อยู่ใน "history" มาใส่ในอาร์เรย์ใหม่ที่สร้างขึ้น.

ตัวอย่างเช่น ถ้า `history` คือ `[[null,null,null], ["X",null,null]]` และ `nextSquares` คือ `["X",null,"O"]`, อาร์เรย์ใหม่จาก `[...history, nextSquares]` จะกลายเป็น `[[null,null,null], ["X",null,null], ["X",null,"O"]]`.

ณ ขั้นตอนนี้ คุณได้ย้ายสถานะ (state) ที่อยู่ในคอมโพเนนต์เกม `(Game component)` และผู้ใช้ (UI) สามารถใช้งานได้เต็มรูปแบบ เช่นเดียวกับก่อนที่คุณจะปรับแก้ไขโค้ด ดังนั้น โค้ดที่คุณทำอยู่น่าจะเหมือนกับตัวอย่างที่ถูกแสดงในที่นี่:

<table>
  <tr>
   <td width="50%">

```jsx
import { useState } from 'react';

function Square({ value, onSquareClick }) {
  return (
    <button className="square" onClick={onSquareClick}>
      {value}
    </button>
  );
}

function Board({ xIsNext, squares, onPlay }) {
  function handleClick(i) {
    if (calculateWinner(squares) || squares[i]) {
      return;
    }
    const nextSquares = squares.slice();
    if (xIsNext) {
      nextSquares[i] = 'X';
    } else {
      nextSquares[i] = 'O';
    }
    onPlay(nextSquares);
  }

  const winner = calculateWinner(squares);
  let status;
  if (winner) {
    status = 'Winner: ' + winner;
  } else {
    status = 'Next player: ' + (xIsNext ? 'X' : 'O');
  }

  return (
    <>
      <div className="status">{status}</div>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
        <Square value={squares[1]} onSquareClick={() => handleClick(1)} />
        <Square value={squares[2]} onSquareClick={() => handleClick(2)} />
      </div>
      <div className="board-row">
        <Square value={squares[3]} onSquareClick={() => handleClick(3)} />
        <Square value={squares[4]} onSquareClick={() => handleClick(4)} />
        <Square value={squares[5]} onSquareClick={() => handleClick(5)} />
      </div>
      <div className="board-row">
        <Square value={squares[6]} onSquareClick={() => handleClick(6)} />
        <Square value={squares[7]} onSquareClick={() => handleClick(7)} />
        <Square value={squares[8]} onSquareClick={() => handleClick(8)} />
      </div>
    </>
  );
}

export default function Game() {
  const [xIsNext, setXIsNext] = useState(true);
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const currentSquares = history[history.length - 1];

  function handlePlay(nextSquares) {
    setHistory([...history, nextSquares]);
    setXIsNext(!xIsNext);
  }

  return (
    <div className="game">
      <div className="game-board">
        <Board xIsNext={xIsNext} squares={currentSquares} onPlay={handlePlay} />
      </div>
      <div className="game-info">
        <ol>{/*TODO*/}</ol>
      </div>
    </div>
  );
}

function calculateWinner(squares) {
  const lines = [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
    [0, 4, 8],
    [2, 4, 6],
  ];
  for (let i = 0; i < lines.length; i++) {
    const [a, b, c] = lines[i];
    if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
      return squares[a];
    }
  }
  return null;
}
```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/337ca3c1-bdb1-4db3-ac3b-940c76c49166">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/wxdz6z?file=%2FApp.js&utm_medium=sandpack)

## แสดงการเล่นที่ผ่านมา

เนื่องจากคุณได้บันทึกประวัติการเล่นเกมเอ็กซ์โอ แล้ว คุณสามารถแสดงรายการของการเดินเกมที่ผ่านมาให้ผู้เล่นดูได้แล้ว

องค์ประกอบของ React เช่น `<button>` จริงๆ แล้วก็เป็นอ็อบเจ็กต์ของ JavaScript ธรรมดา ที่คุณสามารถนำไปใช้ในโปรแกรมของคุณได้ และถ้าคุณต้องการแสดงหลายๆ องค์ประกอบใน React, คุณสามารถใช้อาร์เรย์ (หรือ "รายการ") ขององค์ประกอบ React ในการแสดงผลได้.

คุณมีอาร์เรย์ (หรือว่า "ลิสต์") ที่เก็บประวัติการเดินเกม (history) ไว้ในสถานะ (state) ของโปรแกรมคุณ ตอนนี้ งานที่คุณต้องทำคือการเปลี่ยนลิสต์นี้จากข้อมูลปกติเป็นองค์ประกอบ React (ที่ใช้ในการสร้าง UI หรือ "หน้าตา" ของโปรแกรม) วิธีการทำใน JavaScript คือการใช้ฟังก์ชันที่ชื่อว่า [`map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) ในการแปลงแต่ละข้อมูลในลิสต์เดิมเป็นรูปแบบใหม่ที่คุณต้องการ.

```jsx
[1, 2, 3].map((x) => x * 2) // [2, 4, 6]
```

คุณจะใช้ฟังก์ชัน `map` เพื่อเปลี่ยนประวัติการเดินเกม (`history`) ของคุณให้กลายเป็นองค์ประกอบของ React ซึ่งทำหน้าที่เป็นปุ่มบนหน้าจอ จากนั้นคุณจะแสดงรายการของปุ่มที่เมื่อผู้เล่นคลิก จะสามารถ"กระโดด" กลับไปยังรอบของเกมในอดีต คุณจะทำการ `map` ตามประวัติเดิน (`history`) นี้ในส่วนของคอมโพเนนท์ Game ในโปรแกรมของคุณ.

```jsx
export default function Game() {
  const [xIsNext, setXIsNext] = useState(true);
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const currentSquares = history[history.length - 1];

  function handlePlay(nextSquares) {
    setHistory([...history, nextSquares]);
    setXIsNext(!xIsNext);
  }

  function jumpTo(nextMove) {
    // TODO
  }

  const moves = history.map((squares, move) => {
    let description;
    if (move > 0) {
      description = 'Go to move #' + move;
    } else {
      description = 'Go to game start';
    }
    return (
      <li>
        <button onClick={() => jumpTo(move)}>{description}</button>
      </li>
    );
  });

  return (
    <div className="game">
      <div className="game-board">
        <Board xIsNext={xIsNext} squares={currentSquares} onPlay={handlePlay} />
      </div>
      <div className="game-info">
        <ol>{moves}</ol>
      </div>
    </div>
  );
}
```

คุณสามารถดูว่าโค้ดของคุณควรจะเป็นอย่างไรจากตัวอย่างที่แสดงให้ดู แต่คุณควรจะสังเกตว่า จะมีข้อผิดพลาดปรากฏขึ้นในคอนโซลของเครื่องมือสำหรับนักพัฒนา (developer tools console) ที่บอกว่า "คำเตือน: ทุกๆ องค์ประกอบในลิสต์หรือตัวควบคุม (array or iterator) ควรจะมีคุณสมบัติ 'key' ที่ไม่ซ้ำกัน โปรดตรวจสอบวิธีการแสดงผล (render method) ของ `Game`" คุณจะแก้ไขปัญหานี้ในขั้นตอนถัดไป.

<table>
  <tr>
   <td width="50%">

```jsx
import { useState } from 'react';

function Square({ value, onSquareClick }) {
  return (
    <button className="square" onClick={onSquareClick}>
      {value}
    </button>
  );
}

function Board({ xIsNext, squares, onPlay }) {
  function handleClick(i) {
    if (calculateWinner(squares) || squares[i]) {
      return;
    }
    const nextSquares = squares.slice();
    if (xIsNext) {
      nextSquares[i] = 'X';
    } else {
      nextSquares[i] = 'O';
    }
    onPlay(nextSquares);
  }

  const winner = calculateWinner(squares);
  let status;
  if (winner) {
    status = 'Winner: ' + winner;
  } else {
    status = 'Next player: ' + (xIsNext ? 'X' : 'O');
  }

  return (
    <>
      <div className="status">{status}</div>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
        <Square value={squares[1]} onSquareClick={() => handleClick(1)} />
        <Square value={squares[2]} onSquareClick={() => handleClick(2)} />
      </div>
      <div className="board-row">
        <Square value={squares[3]} onSquareClick={() => handleClick(3)} />
        <Square value={squares[4]} onSquareClick={() => handleClick(4)} />
        <Square value={squares[5]} onSquareClick={() => handleClick(5)} />
      </div>
      <div className="board-row">
        <Square value={squares[6]} onSquareClick={() => handleClick(6)} />
        <Square value={squares[7]} onSquareClick={() => handleClick(7)} />
        <Square value={squares[8]} onSquareClick={() => handleClick(8)} />
      </div>
    </>
  );
}

export default function Game() {
  const [xIsNext, setXIsNext] = useState(true);
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const currentSquares = history[history.length - 1];

  function handlePlay(nextSquares) {
    setHistory([...history, nextSquares]);
    setXIsNext(!xIsNext);
  }

  function jumpTo(nextMove) {
    // TODO
  }

  const moves = history.map((squares, move) => {
    let description;
    if (move > 0) {
      description = 'Go to move #' + move;
    } else {
      description = 'Go to game start';
    }
    return (
      <li>
        <button onClick={() => jumpTo(move)}>{description}</button>
      </li>
    );
  });

  return (
    <div className="game">
      <div className="game-board">
        <Board xIsNext={xIsNext} squares={currentSquares} onPlay={handlePlay} />
      </div>
      <div className="game-info">
        <ol>{moves}</ol>
      </div>
    </div>
  );
}

function calculateWinner(squares) {
  const lines = [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
    [0, 4, 8],
    [2, 4, 6],
  ];
  for (let i = 0; i < lines.length; i++) {
    const [a, b, c] = lines[i];
    if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
      return squares[a];
    }
  }
  return null;
}


```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/2a882a18-028e-4a2f-8c9a-078cb2cd0ac1">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/n8uf4l?file=/App.js&utm_medium=sandpack)

เมื่อคุณทำการวนลูปด้วยฟังก์ชัน `map` บนอาร์เรย์ `history` อาร์กิวเมนต์ `squares` จะยึดตามทุก-ทุกสมาชิกในอาร์เรย์ `history` ในขณะที่อาร์กิวเมนต์ `move` จะนับเป็นตัวเลขแทนลำดับหรือดัชนีของอาร์เรย์ อย่างเช่น `0`, `1`, `2`, ... เป็นต้น ปกติแล้ว คุณอาจจะต้องการสมาชิกของอาร์เรย์ แต่สำหรับงานนี้คือการสร้างรายการของขั้นตอนการเล่น คุณต้องการเฉพาะดัชนีเท่านั้นเพื่อแทนขั้นตอนนั้นๆ

สำหรับทุกๆ ขั้นตอนในประวัติการเล่นเกมฟิกเซ็ตโต, คุณจะสร้างรายการ `<li>` ที่มีปุ่ม `<button>` อยู่ข้างใน และปุ่มนี้จะมีตัวจัดการเหตุการณ์ `onClick` ที่จะเรียกฟังก์ชันที่ชื่อว่า `jumpTo` (ซึ่งคุณยังไม่ได้สร้างขึ้นมาในขณะนี้)

ในตอนนี้ คุณจะเห็นรายการแสดงขั้นตอนที่ผู้เล่นทำการเดินเกม แต่ในเครื่องมือสำหรับนักพัฒนา (developer tools) จะมีข้อผิดพลาดเกี่ยวกับ "key" ปรากฏขึ้น มาทำความเข้าใจเกี่ยวกับความหมายของข้อผิดพลาดเรื่อง "key" นี้กันครับ

## Picking a key

เมื่อคุณแสดงรายการออกมาบนหน้าจอ ซอฟต์แวร์ React จะจดจำข้อมูลของแต่ละรายการที่แสดง แล้วเมื่อคุณทำการเปลี่ยนแปลงรายการนี้ ไม่ว่าจะเป็นการเพิ่ม ลบ จัดเรียงใหม่ หรืออัปเดตรายการ React จะต้องทำการตรวจสอบว่าสิ่งที่เปลี่ยนแปลงคืออะไร

ลองนึกภาพการเปลี่ยนจาก

```jsx
<li>Alexa: 7 tasks left</li>
<li>Ben: 5 tasks left</li>
```

ไปเป็น

```jsx
<li>Ben: 9 tasks left</li>
<li>Claudia: 8 tasks left</li>
<li>Alexa: 5 tasks left</li>
```

เพิ่มเติมจากการนับที่มีการอัปเดต, หากมีคนจริงอ่านสิ่งนี้ คงคาดเดาได้ว่าคุณได้เปลี่ยนลำดับของ Alexa และ Ben และแทรก Claudia ไว้ระหว่าง Alexa และ Ben อย่างไรก็ตาม, React เป็นโปรแกรมคอมพิวเตอร์ และไม่สามารถทราบว่าคุณตั้งใจทำอะไร ดังนั้นคุณต้องกำหนดคุณสมบัติที่เรียกว่า 'key' สำหรับแต่ละรายการในรายการ เพื่อแยกแยะรายการนั้นๆจากรายการอื่นๆที่อยู่ในชุดเดียวกัน ถ้าข้อมูลของคุณมาจากฐานข้อมูล รหัสฐานข้อมูลของ Alexa, Ben และ Claudia สามารถใช้เป็น 'keys' ได้.

```jsx
<li key={user.id}>
  {user.name}: {user.taskCount} tasks left
</li>
```

เมื่อมีการเรนเดอร์รายการใหม่, React จะนำ 'key' ของแต่ละรายการแล้วไปค้นในรายการที่เคยมีก่อนหน้า เพื่อหา 'key' ที่ตรงกัน ถ้ารายการใหม่มี 'key' ที่ไม่เคยมีอยู่ในรายการเดิม React จะสร้างคอมโพเนนท์ใหม่ ถ้ารายการใหม่ไม่มี 'key' ที่เคยมีอยู่ในรายการเดิม React จะทำการลบคอมโพเนนท์เดิมนั้นทิ้ง แต่ถ้า 'key' ของทั้งสองรายการเหมือนกัน คอมโพเนนท์ที่สอดคล้องกับ 'key' นั้นจะถูกย้ายไปยังตำแหน่งที่ตรงกับรายการใหม่.

'Key' บอก React ว่าแต่ละคอมโพเนนท์นั้นคืออะไร ทำให้ React สามารถรักษาสถานะ (state) ของคอมโพเนนท์นั้นได้ ในระหว่างการเรนเดอร์ใหม่ ถ้า 'key' ของคอมโพเนนท์มีการเปลี่ยนแปลง คอมโพเนนท์นั้นจะถูกทำลายและสร้างขึ้นมาใหม่ พร้อมด้วยสถานะ (state) ใหม่.

`Key` คือคุณสมบัติที่ถูกกำหนดให้เฉพาะใน React หลังจากที่สร้าง element, React จะดึง `key` นี้ออกมาแล้วเก็บไว้ใน element ที่สร้างขึ้น แม้ว่า `key` อาจดูเหมือนถูกส่งผ่านไปเป็นส่วนหนึ่งของ props แต่จริงๆ แล้ว React จะใช้ `key` นี้อย่างอัตโนมัติเพื่อตัดสินว่าควรจะปรับปรุง components ไหนบ้าง และไม่มีทางที่ component จะสามารถทราบได้ว่า `key` ที่สร้างโดย component ระดับบนคืออะไร.

แนะนำให้คุณจัดการ 'key' ที่เหมาะสมเสมอเมื่อคุณสร้างรายการที่เปลี่ยนแปลงได้ ถ้าคุณไม่มี 'key' ที่เหมาะสม คุณอาจต้องคิดถึงวิธีการปรับโครงสร้างข้อมูลของคุณเพื่อที่จะมี 'key' ที่ตรงตามความต้องการ.

ถ้าคุณไม่ได้กำหนด 'key' สำหรับคอมโพเนนต์ใน React, ระบบจะแสดงข้อผิดพลาดและจะใช้ลำดับของ array (index) เป็น 'key' โดยอัตโนมัติ การใช้ลำดับของ array เป็น 'key' นั้นจะเป็นปัญหาเมื่อคุณต้องการเปลี่ยนการจัดเรียงของรายการ หรือเพิ่ม/ลบรายการ

ตัวอย่างเช่น ถ้าคุณระบุ `key={i}` (ที่นี่ 'i' คือ index ของ array) เพื่อไม่ให้แสดงข้อผิดพลาด แต่วิธีนี้ก็ยังมีปัญหาเหมือนกับการใช้ลำดับของ array เป็น 'key' ดังนั้น ไม่แนะนำให้ทำแบบนี้ในสถานการณ์ทั่วไป


'key' ใน React ไม่จำเป็นต้องเป็นที่เดียวทั่วโลกหมายความว่า 'key' ไม่จำเป็นต้องไม่ซ้ำกันในทุกคอมโพเนนต์ทั่วโปรแกรม แต่มันจำเป็นต้องไม่ซ้ำกันเฉพาะภายในคอมโพเนนต์ที่เดียวกัน หรือคอมโพเนนต์ที่อยู่ในลำดับเดียวกัน (พี่น้อง) เท่านั้น นั่นคือ ถ้าคุณมีสองคอมโพเนนต์ที่ต่างกันอยู่ภายในคอมโพเนนต์เดียวกัน แต่ละคอมโพเนนต์นั้นจำเป็นต้องมี 'key' ที่ไม่ซ้ำกัน

## Implementing time travel 

"tic-tac-toe" คือเกมที่เราเรียกว่า "เกม X-O" โดยปกติเราจะวาดกริด 3x3 แล้วสลับกันวาด O และ X จนกว่าจะมีฝ่ายใดฝ่ายหนึ่งวาดได้เป็นแนวตรง แนวนอน หรือแนวทแยง 3 ตัวจะชนะ ในบริบทนี้ หมายถึงแต่ละขั้นตอนของการวาด O และ X ที่เกิดขึ้น ซึ่งจะมีลำดับที่ไม่เปลี่ยนแปลง จึงสามารถใช้ลำดับขั้นตอนนั้นเป็นคีย์ได้

ในฟังก์ชัน `Game`, คุณสามารถเพิ่ม `key` ได้โดยใช้ `<li key={move}>` แล้วถ้าคุณโหลดเกมที่แสดงผลใหม่, ข้อผิดพลาด(warning) "key" ของ React ควรจะหายไป

```jsx
const moves = history.map((squares, move) => {
  //...
  return (
    <li key={move}>
      <button onClick={() => jumpTo(move)}>{description}</button>
    </li>
  );
});
```

<table>
  <tr>
   <td width="50%">

```jsx
import { useState } from 'react';

function Square({ value, onSquareClick }) {
  return (
    <button className="square" onClick={onSquareClick}>
      {value}
    </button>
  );
}

function Board({ xIsNext, squares, onPlay }) {
  function handleClick(i) {
    if (calculateWinner(squares) || squares[i]) {
      return;
    }
    const nextSquares = squares.slice();
    if (xIsNext) {
      nextSquares[i] = 'X';
    } else {
      nextSquares[i] = 'O';
    }
    onPlay(nextSquares);
  }

  const winner = calculateWinner(squares);
  let status;
  if (winner) {
    status = 'Winner: ' + winner;
  } else {
    status = 'Next player: ' + (xIsNext ? 'X' : 'O');
  }

  return (
    <>
      <div className="status">{status}</div>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
        <Square value={squares[1]} onSquareClick={() => handleClick(1)} />
        <Square value={squares[2]} onSquareClick={() => handleClick(2)} />
      </div>
      <div className="board-row">
        <Square value={squares[3]} onSquareClick={() => handleClick(3)} />
        <Square value={squares[4]} onSquareClick={() => handleClick(4)} />
        <Square value={squares[5]} onSquareClick={() => handleClick(5)} />
      </div>
      <div className="board-row">
        <Square value={squares[6]} onSquareClick={() => handleClick(6)} />
        <Square value={squares[7]} onSquareClick={() => handleClick(7)} />
        <Square value={squares[8]} onSquareClick={() => handleClick(8)} />
      </div>
    </>
  );
}

export default function Game() {
  const [xIsNext, setXIsNext] = useState(true);
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const currentSquares = history[history.length - 1];

  function handlePlay(nextSquares) {
    setHistory([...history, nextSquares]);
    setXIsNext(!xIsNext);
  }

  function jumpTo(nextMove) {
    // TODO
  }

  const moves = history.map((squares, move) => {
    let description;
    if (move > 0) {
      description = 'Go to move #' + move;
    } else {
      description = 'Go to game start';
    }
    return (
      <li key={move}>
        <button onClick={() => jumpTo(move)}>{description}</button>
      </li>
    );
  });

  return (
    <div className="game">
      <div className="game-board">
        <Board xIsNext={xIsNext} squares={currentSquares} onPlay={handlePlay} />
      </div>
      <div className="game-info">
        <ol>{moves}</ol>
      </div>
    </div>
  );
}

function calculateWinner(squares) {
  const lines = [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
    [0, 4, 8],
    [2, 4, 6],
  ];
  for (let i = 0; i < lines.length; i++) {
    const [a, b, c] = lines[i];
    if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
      return squares[a];
    }
  }
  return null;
}
```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/7ed54896-486f-406f-bd5a-957bdf5d3b0e">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/h9hxyv?file=%2FApp.js&utm_medium=sandpack)

ก่อนที่คุณจะสามารถสร้างฟังก์ชัน `jumpTo` ซึ่งทำหน้าที่ให้เราสามารถกลับไปยังขั้นตอนที่ผ่านมาได้ในเกม, คุณจำเป็นต้องเพิ่มความสามารถในส่วนคอมโพเนนต์ `Game` ที่จะจดจำขั้นตอนที่ผู้เล่นกำลังดูอยู่ วิธีการทำนี้คือ สร้างตัวแปรสถานะใหม่ขึ้นมาชื่อว่า `currentMove` และตั้งค่าเริ่มต้นให้เป็น 0:

```jsx
export default function Game() {
  const [xIsNext, setXIsNext] = useState(true);
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const [currentMove, setCurrentMove] = useState(0);
  const currentSquares = history[history.length - 1];
  //...
}
```

ต่อจากนั้น คุณควรทำการอัพเดทฟังก์ชัน `jumpTo` ภายในคอมโพเนนต์ `Game` ให้สามารถปรับปรุง `currentMove` นั่นคือ คุณจะตั้งค่า `xIsNext` เป็น `true` ถ้าหากค่าที่คุณจะเปลี่ยน `currentMove` เป็นเป็นจำนวนคู่

```jsx
export default function Game() {
  // ...
  function jumpTo(nextMove) {
    setCurrentMove(nextMove);
    setXIsNext(nextMove % 2 === 0);
  }
  //...
}
```

คุณจะทำการเปลี่ยนแปลงสองจุดในฟังก์ชัน `handlePlay` ของคอมโพเนนต์ `Game` ซึ่งจะถูกเรียกขึ้นเมื่อคุณคลิกที่ช่องว่างใดช่องว่างหนึ่ง

* ในกรณีที่คุณ "ย้อนกลับไปในอดีต" แล้วทำการเดินใหม่จากจุดนั้น คุณจะต้องการเก็บประวัติเฉพาะถึงจุดนั้นเท่านั้น แทนที่จะเพิ่ม `nextSquares` หลังจากทุกรายการใน `history` (โดยใช้ spread syntax `...`), คุณจะเพิ่มมันหลังจากทุกรายการใน `history.slice(0, currentMove + 1)` ซึ่งหมายความว่าคุณจะเก็บเฉพาะส่วนนั้นของประวัติเก่า.
* ทุกครั้งที่ทำการเดิน คุณจำเป็นต้องปรับปรุง `currentMove` ให้ชี้ไปยังรายการประวัติที่ล่าสุด.

```jsx
function handlePlay(nextSquares) {
  const nextHistory = [...history.slice(0, currentMove + 1), nextSquares];
  setHistory(nextHistory);
  setCurrentMove(nextHistory.length - 1);
  setXIsNext(!xIsNext);
}
```

สุดท้ายนี้, คุณจะแก้ไขคอมโพเนนต์ Game ให้แสดงผลเดินที่เลือกในปัจจุบัน, แทนที่จะแสดงผลเดินที่สุดท้ายเสมอ:

```jsx
export default function Game() {
  const [xIsNext, setXIsNext] = useState(true);
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const [currentMove, setCurrentMove] = useState(0);
  const currentSquares = history[currentMove];

  // ...
}
```
เมื่อคุณคลิกที่ขั้นตอนเก่าใด ๆ ที่เคยเล่นในเกม ")-O" หน้าจอเกมจะทำการเปลี่ยนแปลงไปยังสถานะที่เกิดขึ้นหลังจากการเดินขั้นตอนนั้นทันที นั่นคือ คุณจะเห็นบอร์ดเกมแสดงผลว่าหลังจากขั้นตอนนั้น ๆ ที่คุณเลือก บอร์ดเกมมีรูปแบบหรือสถานะเป็นอย่างไรบ้าง.

<table>
  <tr>
   <td width="50%">

```jsx
import { useState } from 'react';

function Square({value, onSquareClick}) {
  return (
    <button className="square" onClick={onSquareClick}>
      {value}
    </button>
  );
}

function Board({ xIsNext, squares, onPlay }) {
  function handleClick(i) {
    if (calculateWinner(squares) || squares[i]) {
      return;
    }
    const nextSquares = squares.slice();
    if (xIsNext) {
      nextSquares[i] = 'X';
    } else {
      nextSquares[i] = 'O';
    }
    onPlay(nextSquares);
  }

  const winner = calculateWinner(squares);
  let status;
  if (winner) {
    status = 'Winner: ' + winner;
  } else {
    status = 'Next player: ' + (xIsNext ? 'X' : 'O');
  }

  return (
    <>
      <div className="status">{status}</div>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
        <Square value={squares[1]} onSquareClick={() => handleClick(1)} />
        <Square value={squares[2]} onSquareClick={() => handleClick(2)} />
      </div>
      <div className="board-row">
        <Square value={squares[3]} onSquareClick={() => handleClick(3)} />
        <Square value={squares[4]} onSquareClick={() => handleClick(4)} />
        <Square value={squares[5]} onSquareClick={() => handleClick(5)} />
      </div>
      <div className="board-row">
        <Square value={squares[6]} onSquareClick={() => handleClick(6)} />
        <Square value={squares[7]} onSquareClick={() => handleClick(7)} />
        <Square value={squares[8]} onSquareClick={() => handleClick(8)} />
      </div>
    </>
  );
}

export default function Game() {
  const [xIsNext, setXIsNext] = useState(true);
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const [currentMove, setCurrentMove] = useState(0);
  const currentSquares = history[currentMove];

  function handlePlay(nextSquares) {
    const nextHistory = [...history.slice(0, currentMove + 1), nextSquares];
    setHistory(nextHistory);
    setCurrentMove(nextHistory.length - 1);
    setXIsNext(!xIsNext);
  }

  function jumpTo(nextMove) {
    setCurrentMove(nextMove);
    setXIsNext(nextMove % 2 === 0);
  }

  const moves = history.map((squares, move) => {
    let description;
    if (move > 0) {
      description = 'Go to move #' + move;
    } else {
      description = 'Go to game start';
    }
    return (
      <li key={move}>
        <button onClick={() => jumpTo(move)}>{description}</button>
      </li>
    );
  });

  return (
    <div className="game">
      <div className="game-board">
        <Board xIsNext={xIsNext} squares={currentSquares} onPlay={handlePlay} />
      </div>
      <div className="game-info">
        <ol>{moves}</ol>
      </div>
    </div>
  );
}

function calculateWinner(squares) {
  const lines = [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
    [0, 4, 8],
    [2, 4, 6],
  ];
  for (let i = 0; i < lines.length; i++) {
    const [a, b, c] = lines[i];
    if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
      return squares[a];
    }
  }
  return null;
}
```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/5df38b3e-559d-4fbb-b98f-237e0b0aa65c">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/8ykigd?file=%2FApp.js&utm_medium=sandpack)

## การล้างข้อมูลขั้นสุดท้าย

ถ้าคุณมองโค้ดอย่างใกล้ชิด, คุณอาจจะสังเกตว่า `xIsNext จะเท่ากับ true` เมื่อ `currentMove` เป็นเลขคู่ และ `xIsNext จะเท่ากับ false` เมื่อ `currentMove` เป็นเลขคี่ หมายความว่าถ้าคุณทราบค่าของ `currentMove`, คุณก็สามารถรู้ค่าของ `xIsNext` ได้เสมอ.

โปรแกรมเมอร์ส่วนใหญ่จะพยายามหลีกเลี่ยงการเก็บข้อมูลซ้ำในสถานะของโปรแกรม (state). ข้อมูลซ้ำๆนี้อาจทำให้เกิดข้อผิดพลาดและทำให้โค้ดยากต่อการเข้าใจ. 

ในกรณีนี้, `xIsNext` และ `currentMove` คือข้อมูลที่ซ้ำกัน. คุณสามารถคำนวณค่า `xIsNext` จาก `currentMove` ได้ (ถ้า `currentMove` เป็นเลขคู่, `xIsNext` คือ true; ถ้าเป็นเลขคี่, `xIsNext` คือ false) ดังนั้น, คุณไม่จำเป็นต้องเก็บ `xIsNext` เป็นสถานะที่แยกจากกันใน `Game`. 

คำแนะนำคือ คุณควรปรับโค้ดในส่วน `Game` ให้ไม่เก็บ `xIsNext` เป็น state variable แยกต่างหาก แต่ให้คำนวณค่า `xIsNext` จาก `currentMove` แทน.

```jsx
export default function Game() {
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const [currentMove, setCurrentMove] = useState(0);
  const xIsNext = currentMove % 2 === 0;
  const currentSquares = history[currentMove];

  function handlePlay(nextSquares) {
    const nextHistory = [...history.slice(0, currentMove + 1), nextSquares];
    setHistory(nextHistory);
    setCurrentMove(nextHistory.length - 1);
  }

  function jumpTo(nextMove) {
    setCurrentMove(nextMove);
  }
  // ...
}
```

ตอนนี้คุณไม่จำเป็นต้องประกาศ `xIsNext` ใน state หรือเรียกใช้ `setXIsNext` อีกต่อไป เพราะเราได้ทำการปรับโค้ดให้คำนวณค่า `xIsNext` จาก `currentMove` แทน ดังนั้น, ค่า `xIsNext` จะไม่มีโอกาสไม่สอดคล้องกับ `currentMove` แม้ว่าคุณจะทำความผิดพลาดขณะเขียนโค้ดของ components ของคุณ 

กล่าวอีกนัยหนึ่ง, การทำแบบนี้จะช่วยป้องกันปัญหาที่เกิดจากข้อมูลไม่สอดคล้องกันระหว่าง `xIsNext` และ `currentMove`, ทำให้โค้ดของคุณมีความน่าเชื่อถือและง่ายต่อการดูแลรักษามากขึ้น.

## Wrapping up

ยินดีด้วย! คุณได้สร้างเกม X-O ที่:
* ให้คุณเล่น X-O
* แสดงเมื่อผู้เล่นชนะเกม,
* เก็บประวัติของเกมขณะที่เกมกำลังดำเนินไป,
* อนุญาตให้ผู้เล่นตรวจสอบประวัติของเกมและดูเวอร์ชันก่อนหน้าของบอร์ดเกม.

งานดีมาก! เราหวังว่าคุณจะรู้สึกว่าตอนนี้คุณมีความเข้าใจที่ดีเกี่ยวกับการทำงานของ React.

ตรวจสอบผลสุดท้ายที่นี่:

<table>
  <tr>
   <td width="50%">

```jsx
import { useState } from 'react';

function Square({ value, onSquareClick }) {
  return (
    <button className="square" onClick={onSquareClick}>
      {value}
    </button>
  );
}

function Board({ xIsNext, squares, onPlay }) {
  function handleClick(i) {
    if (calculateWinner(squares) || squares[i]) {
      return;
    }
    const nextSquares = squares.slice();
    if (xIsNext) {
      nextSquares[i] = 'X';
    } else {
      nextSquares[i] = 'O';
    }
    onPlay(nextSquares);
  }

  const winner = calculateWinner(squares);
  let status;
  if (winner) {
    status = 'Winner: ' + winner;
  } else {
    status = 'Next player: ' + (xIsNext ? 'X' : 'O');
  }

  return (
    <>
      <div className="status">{status}</div>
      <div className="board-row">
        <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
        <Square value={squares[1]} onSquareClick={() => handleClick(1)} />
        <Square value={squares[2]} onSquareClick={() => handleClick(2)} />
      </div>
      <div className="board-row">
        <Square value={squares[3]} onSquareClick={() => handleClick(3)} />
        <Square value={squares[4]} onSquareClick={() => handleClick(4)} />
        <Square value={squares[5]} onSquareClick={() => handleClick(5)} />
      </div>
      <div className="board-row">
        <Square value={squares[6]} onSquareClick={() => handleClick(6)} />
        <Square value={squares[7]} onSquareClick={() => handleClick(7)} />
        <Square value={squares[8]} onSquareClick={() => handleClick(8)} />
      </div>
    </>
  );
}

export default function Game() {
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const [currentMove, setCurrentMove] = useState(0);
  const xIsNext = currentMove % 2 === 0;
  const currentSquares = history[currentMove];

  function handlePlay(nextSquares) {
    const nextHistory = [...history.slice(0, currentMove + 1), nextSquares];
    setHistory(nextHistory);
    setCurrentMove(nextHistory.length - 1);
  }

  function jumpTo(nextMove) {
    setCurrentMove(nextMove);
  }

  const moves = history.map((squares, move) => {
    let description;
    if (move > 0) {
      description = 'Go to move #' + move;
    } else {
      description = 'Go to game start';
    }
    return (
      <li key={move}>
        <button onClick={() => jumpTo(move)}>{description}</button>
      </li>
    );
  });

  return (
    <div className="game">
      <div className="game-board">
        <Board xIsNext={xIsNext} squares={currentSquares} onPlay={handlePlay} />
      </div>
      <div className="game-info">
        <ol>{moves}</ol>
      </div>
    </div>
  );
}

function calculateWinner(squares) {
  const lines = [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
    [0, 4, 8],
    [2, 4, 6],
  ];
  for (let i = 0; i < lines.length; i++) {
    const [a, b, c] = lines[i];
    if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
      return squares[a];
    }
  }
  return null;
}
```

  </td>
   <td width="50%">
       <img width="100%" alt="image" src="https://github.com/pok9/learn_react/assets/47868032/2640eb55-07a7-4a08-ba75-994df006cbd7">
    </td>
  </tr>
</table>

[ลองเล่นได้ที่นี่](https://codesandbox.io/s/8ykigd?file=%2FApp.js&utm_medium=sandpack)

ถ้าคุณมีเวลาว่างหรือต้องการฝึกทักษะ React ใหม่ของคุณ นี่คือข้อเสนอแนะบางอย่างที่คุณสามารถทำเพื่อปรับปรุงเกม X-O ของคุณ ซึ่งเรียงตามความยากจากน้อยไปมาก:

1. ถ้าเป็นตาของคุณเดิน ให้โชว์ “You are at move #…” แทนปุ่ม(เปลี่ยนจาก Go to move #...)
2. เขียนโค้ดใหม่สำหรับ `Board` โดยใช้ loop สองรอบเพื่อสร้างช่องที่ต้องการ แทนที่จะเขียนโค้ดแบบ (hardcoding) ลงไป. แทนที่จะเขียนโค้ดสร้างแต่ละช่อง (squares) ในเกม X-O โดยตรง, คุณสามารถใช้ (loops) สองรอบเพื่อสร้างช่องทั้งหมด. วิธีนี้จะทำให้โค้ดของคุณมีความยืดหยุ่นและง่ายต่อการจัดการมากขึ้น.
3. เพิ่มปุ่มสลับ (toggle button) ที่ช่วยให้คุณเรียงลำดับการเดินในเกม X-O ได้ ไม่ว่าจะเป็นลำดับจากน้อยไปมาก (ascending) หรือจากมากไปน้อย (descending). ในที่นี่, คุณจะเพิ่มปุ่มในแอปพลิเคชัน React ของคุณ ซึ่งเมื่อผู้ใช้คลิกปุ่มนี้, จะสามารถเปลี่ยนการเรียงลำดับของการเดินในเกม X-O ได้ไม่ว่าจะเป็นการเรียงลำดับจากการเดินแรกไปถึงการเดินล่าสุด หรือจากการเดินล่าสุดไปถึงการเดินแรก.
4. ถ้ามีผู้เล่นชนะในเกมX-O, คุณควรจะเน้นสามช่องที่ทำให้ผู้เล่นนั้นชนะ. นี่อาจเป็นการเปลี่ยนสีของช่องเหล่านั้นหรือวิธีการที่สามารถทำให้ผู้เล่นรู้ว่าสามช่องนั้นเป็นต้นกำเนิดของการชนะ. และถ้าเกมสิ้นสุดลงโดยไม่มีใครชนะ, คุณควรจะแสดงข้อความบอกผู้เล่นว่าผลลัพธ์ของเกมคือการเสมอกัน.
5. คุณควรจะแสดงตำแหน่งที่ผู้เล่นทำการเดินในเกม X-O ด้วยรูปแบบ (แถว, คอลัมน์). ตัวอย่างเช่น, ถ้าผู้เล่นเดินที่ช่องที่ตั้งอยู่ที่แถวที่ 2 และคอลัมน์ที่ 3, คุณอาจจะแสดงว่า "(2, 3)". คุณควรจะแสดงข้อมูลนี้ในรายการประวัติการเดิน, ซึ่งเป็นส่วนที่ผู้เล่นสามารถดูได้ว่าเคยทำการเดินไปที่ไหนบ้างในเกมนี้.

ในทั่วทั้งบทเรียนนี้, คุณได้สัมผัสกับแนวคิดของ React ที่รวมถึง elements, components, props, และ state. ตอนนี้ที่คุณได้เห็นวิธีการทำงานของแนวคิดเหล่านี้ในการสร้างเกม, ลองเข้าไปดูใน [Thinking in React](https://react.dev/learn/thinking-in-react) เพื่อดูว่าแนวคิดเดียวกันของ React ทำงานอย่างไรเมื่อสร้าง UI ของแอปพลิเคชัน.