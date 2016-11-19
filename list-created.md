var list = ["drink1", "drink2", "drink3", "drink4", "drink5", "drink6", "drink7", "drink8"];
var i=0;
onEvent("button1", "click", function(event) {
  setScreen(list[0]);
});
onEvent("button2", "click", function(event) {
  setScreen("nope");
});
onEvent("nope", "click", function(event) {
  setScreen("welcome");
});
for (var i = 0; i < list.length; i++) {
  onEvent(list[i],"click", function(event) {
    i++;
    if (i >= list.length){
      i = 0;
    }
    setScreen(list[i]);
  });
}
