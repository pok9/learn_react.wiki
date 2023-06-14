# สอนใช้งาน: Tic-Tac-Toe
คุณจะได้สร้างเกม Tic-Tac-Toe ในหนึ่งในการสอนนี้ และไม่จำเป็นต้องมีความรู้เกี่ยวกับ React มาก่อน คุณจะได้เรียนรู้เทคนิคที่เป็นพื้นฐานสำหรับการสร้างแอพใด ๆ บน React และเมื่อคุณเข้าใจอย่างลึกซึ้ง คุณจะได้ความเข้าใจใน React อย่างลึกซึ้ง.

### **Note**

การสอนนี้เหมาะสำหรับผู้ที่ชอบการเรียนรู้ผ่านการปฏิบัติ และต้องการที่จะลงมือสร้างสิ่งที่สามารถจับต้องได้โดยเร็ว หากคุณชอบการเรียนรู้แต่ละแนวคิดทีละขั้นตอน คุณสามารถเริ่มต้นได้จาก[การอธิบาย UI.](https://react.dev/learn/describing-the-ui)

คำสอนนี้ได้ถูกแบ่งออกเป็นหลายๆ ส่วนเพื่อให้เข้าใจได้ง่ายขึ้น:
* [การจัดเตรียมเรื่องการตั้งค่าให้พร้อมสำหรับการเรียนในบทนี้](https://react.dev/learn/tutorial-tic-tac-toe#setup-for-the-tutorial) จะทำให้คุณมีจุดเริ่มต้นที่ดีในการติดตามบทเรียนต่อไป.
* [ในส่วนของภาพรวมนี้](https://react.dev/learn/tutorial-tic-tac-toe#overview) คุณจะได้เรียนรู้เกี่ยวกับหลักการพื้นฐานของ React ซึ่งประกอบด้วยคอมโพเนนต์ (components), พร็อพส์ (props), และสถานะ (state).
* [เมื่อคุณเสร็จสิ้นเกมนี้](https://react.dev/learn/tutorial-tic-tac-toe#completing-the-game) คุณจะได้เรียนรู้เกี่ยวกับเทคนิคที่ถูกใช้บ่อยที่สุดในการพัฒนาด้วย React.
*  [ขั้นตอนที่คุณเพิ่มความสามารถในการย้อนเวลา](https://react.dev/learn/tutorial-tic-tac-toe#adding-time-travel)ลงในเกมนี้จะทำให้คุณได้รับความเข้าใจที่ลึกซึ้งยิ่งขึ้นเกี่ยวกับส่วนที่ทำให้ React โดดเด่นจากเทคโนโลยีอื่น ๆ.
# งานที่คุณกำลังทำอยู่นี้คืออะไร?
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

เราแนะนำให้คุณลองดูเกม tic-tac-toe ที่อยู่ด้านบนก่อนที่คุณจะดำเนินการกับบทเรียนต่อไปนี้ คุณจะสังเกตเห็นว่ามีรายการที่มีตัวเลขอยู่ทางด้านขวาของกระดานเกม รายการนี้แสดงประวัติของการเดินทางทั้งหมดที่เกิดขึ้นในเกม และรายการนี้จะได้รับการอัปเดตตามที่เกมมีการเดินทางใหม่ๆ.

หลังจากที่คุณได้ทดลองเล่นเกม tic-tac-toe ที่เสร็จสมบูรณ์แล้ว, ให้คุณเลื่อนลงด้านล่าง ในบทเรียนนี้คุณจะเริ่มด้วยแม่แบบที่ง่ายขึ้น ขั้นตอนถัดไปของเราคือการเตรียมพร้อมให้คุณสามารถเริ่มสร้างเกมได้.

# การตั้งค่าสำหรับบทเรียน
คุณสามารถใช้ตัวแก้ไข้โค้ดสดในที่นี้ ด้วยการคลิกที่ "Fork" ที่ตรงมุมบนขวา เพื่อเปิดเป็นแท็บใหม่ผ่านทางเว็บไซต์ CodeSandbox. CodeSandbox นี้ช่วยให้คุณสามารถเขียนโค้ดโดยตรงในเบราว์เซอร์และยังสามารถดูภาพรวมหรือตัวอย่างว่าแอปที่คุณสร้างจะปรากฏอย่างไรกับผู้ใช้งาน. และเมื่อคุณเปิดแท็บใหม่นั้น คุณจะเห็นพื้นที่สี่เหลี่ยมว่าง ๆ และโค้ดเริ่มต้นที่มีอยู่สำหรับบทเรียนนี้.