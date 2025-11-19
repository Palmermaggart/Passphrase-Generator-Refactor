# Passphrase-Generator-Refactor
String[] words = new String[66667];
String word = "";

void setup() { 
  size(1000,800);
  String[] lines = loadStrings("eff_large_wordlist.txt");

  for (int i = 0 ; i < lines.length; i++) {
    String[] results = lines[i].split("\t");
    words[int(results[0])] = results[1];
  }

  textSize(48);
}

void keyPressed() {
  String lookupString = "";

  for (int i = 0; i < 5; i++) {
    lookupString += int(random(0,6)) + 1;
  }
  
  String generated = words[int(lookupString)];
  int idx = int(random(generated.length()));
  char[] chars = generated.toCharArray();
  chars[idx] = Character.toUpperCase(chars[idx]);
  generated = new String(chars);

  word += generated + " ";
}

void draw() {
  background(240);
  fill(120);
  float w = textWidth(word);
  text(word, width/2 - w/2, height/2);
}
