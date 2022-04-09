- ### 캔버스 내 각각의 오브젝트 마다 오브젝트의 색상을 변경하는 속성이 달라 각자 case를 파악하고 처리

```javascript
  //color change
  const colorChange = (e) => {
    let obj = canvas.getActiveObject();
    if (icon === "backgroundColor" || (obj && icon === "backgroundColor")) {
      canvas.backgroundColor = e.target.value;
    } else if (obj) {
      if (!obj.filters && obj.fill !== null && !obj._objects) {
        obj.set({ fill: e.target.value });
      } else if (obj._objects) {
        for (let i = 0; i < obj._objects.length; i++) {
          obj._objects[i].set({
            fill: e.target.value,
          });
        }
      } else if (obj.filters) {
        let tint = new fabric.Image.filters.BlendColor({
          color: e.target.value,
          mode: "multiply",
        });
        obj.filters.push(tint);
        obj.applyFilters();
        obj.filters.pop(); //reset the filter so the obj's color can be changed in response to the color picker
      } else {
        obj.set({ stroke: e.target.value });
      }
    }
    setPickerColor(e.target.value);
    canvas.renderAll();
  };
```

- ### 드로잉 모드가 시작됐을 때의 canvas object length를 state로 저장 </br>
➤ undo 하면 canvas object들에 접근해서 마지막 object를 pop하고 redoData array 에 push </br> (드로잉 모드가 시작됐을 때의 canvas object length랑 현재 canvas object length 가 같아지면 return) 

 ➤ redo 하면 redoData array 의 마지막 object를 pop하고 undoData array에 push하여 해결완료!

```javascript
let redoData = [];
  let undoData = [];
  //Start Free Drawing
  const drawing = (canvas) => {
    let originData = canvas._objects.length;
    setOriginLength(originData);
    setIsDrawing(true);
    canvas.isDrawingMode = true;
    canvas.freeDrawingBrush.color = pickerColor;
    // canvas.freeDrawingCursor = "none";
    canvas.renderAll();
  };

  //undo
  const undo = () => {
    let newLength = canvas._objects.length;
    if (newLength <= originLength) return;
    let popData = canvas._objects.pop();
    redoData.push(popData);
    canvas.renderAll();
  };

  //redo
  const redo = () => {
    if (redoData.length === 0) return;
    let popData = redoData.pop();
    undoData.push(popData);
    canvas._objects.push(popData);
    canvas.renderAll();
  };
```