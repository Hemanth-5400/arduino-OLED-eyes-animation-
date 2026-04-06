# arduino-OLED-eyes-animation-
#include <SPI.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <math.h> // Required for smooth trigonometric animations

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1 
#define SCREEN_ADDRESS 0x3C 

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

// States for demo
int demo_mode = 1;
static const int max_animation_index = 6; // Updated to match new packages
int current_animation_index = 0;

// Reference states
int ref_eye_height = 36;
int ref_eye_width = 30;
int ref_space_between_eye = 16;
int ref_corner_radius = 8;

// Current state of the eyes
float left_eye_height = ref_eye_height;
float left_eye_width = ref_eye_width;
float left_eye_x = 32;
float left_eye_y = 32;

float right_eye_x = 32 + ref_eye_width + ref_space_between_eye;
float right_eye_y = 32;
float right_eye_height = ref_eye_height;
float right_eye_width = ref_eye_width;

// -----------------------------------------------------------------
// BASE RENDERING ENGINE
// -----------------------------------------------------------------

void draw_eyes(bool update = true) {
  display.clearDisplay();        
  
  // Draw Left Eye
  int lx = int(left_eye_x - left_eye_width / 2);
  int ly = int(left_eye_y - left_eye_height / 2);
  display.fillRoundRect(lx, ly, left_eye_width, left_eye_height, ref_corner_radius, SSD1306_WHITE);
  
  // Draw Right Eye
  int rx = int(right_eye_x - right_eye_width / 2);
  int ry = int(right_eye_y - right_eye_height / 2);
  display.fillRoundRect(rx, ry, right_eye_width, right_eye_height, ref_corner_radius, SSD1306_WHITE);    
  
  if (update) {
    display.display();
  }
}

void center_eyes(bool update = true) {
  left_eye_height = ref_eye_height;
  left_eye_width = ref_eye_width;
  right_eye_height = ref_eye_height;
  right_eye_width = ref_eye_width;
  
  left_eye_x = SCREEN_WIDTH / 2 - ref_eye_width / 2 - ref_space_between_eye / 2;
  left_eye_y = SCREEN_HEIGHT / 2;
  right_eye_x = SCREEN_WIDTH / 2 + ref_eye_width / 2 + ref_space_between_eye / 2;
  right_eye_y = SCREEN_HEIGHT / 2;
  
  draw_eyes(update);
}

// -----------------------------------------------------------------
// ANIMATION PACKAGES
// -----------------------------------------------------------------

// Package 1: Smooth Blink
void pkg_Blink(int speed = 8) {
  center_eyes(false);
  // Close
  for (int h = ref_eye_height; h > 2; h -= speed) {
    left_eye_height = h;
    right_eye_height = h;
    draw_eyes();
  }
  // Open
  for (int h = 2; h <= ref_eye_height; h += speed) {
    left_eye_height = h;
    right_eye_height = h;
    draw_eyes();
  }
  center_eyes();
}

// Package 2: Angry Expression (Uses geometric masking)
void pkg_Angry() {
  center_eyes(false);
  
  for (int i = 0; i <= 15; i += 2) {
    draw_eyes(false);
    
    // Masking triangles to cut off the top inner corners of the eyes
    // Left eye mask
    display.fillTriangle(
      left_eye_x - left_eye_width/2 - 5, left_eye_y - ref_eye_height/2 - 5, 
      left_eye_x + left_eye_width/2 + 5, left_eye_y - ref_eye_height/2 + i, 
      left_eye_x + left_eye_width/2 + 5, left_eye_y - ref_eye_height/2 - 15, 
      SSD1306_BLACK);
      
    // Right eye mask
    display.fillTriangle(
      right_eye_x - right_eye_width/2 - 5, right_eye_y - ref_eye_height/2 + i, 
      right_eye_x + right_eye_width/2 + 5, right_eye_y - ref_eye_height/2 - 5, 
      right_eye_x - right_eye_width/2 - 5, right_eye_y - ref_eye_height/2 - 15, 
      SSD1306_BLACK);
      
    display.display();
  }
  delay(1500);
  pkg_Blink();
}

// Package 3: Suspicious / Squinting
void pkg_Suspicious() {
  center_eyes(false);
  
  // Shrink height and move eyes sideways
  for(int i = 0; i < 10; i++) {
    left_eye_height -= 2.5;
    right_eye_height -= 2.5;
    left_eye_x -= 1.5;
    right_eye_x -= 1.5;
    draw_eyes();
  }
  delay(1500);
  
  // Dart eyes to the other side
  for(int i = 0; i < 10; i++) {
    left_eye_x += 3;
    right_eye_x += 3;
    draw_eyes();
  }
  delay(1000);
  pkg_Blink();
}

// Package 4: Dizzy (Uses Trigonometry for smooth circular rotation)
void pkg_Dizzy() {
  center_eyes(false);
  float origin_lx = left_eye_x;
  float origin_ly = left_eye_y;
  float origin_rx = right_eye_x;
  float origin_ry = right_eye_y;
  
  int radius = 8;
  
  for(int angle = 0; angle < 720; angle += 15) { // Two full rotations
    float rad = angle * (PI / 180.0);
    
    left_eye_x = origin_lx + cos(rad) * radius;
    left_eye_y = origin_ly + sin(rad) * radius;
    
    right_eye_x = origin_rx + cos(rad) * radius;
    right_eye_y = origin_ry + sin(rad) * radius;
    
    // Slight size wobble for extra dizziness effect
    left_eye_height = ref_eye_height + sin(rad * 2) * 4;
    right_eye_height = ref_eye_height + cos(rad * 2) * 4;
    
    draw_eyes();
  }
  center_eyes();
}

// Package 5: Happy / Cute
void pkg_Happy() {
  center_eyes(false);
  
  for(int offset = 0; offset <= 12; offset += 2) {
    draw_eyes(false);
    
    // Draw inverted arcs/triangles over the bottom to simulate cheeks pushing up
    display.fillCircle(left_eye_x, left_eye_y + ref_eye_height/2 + 4 - offset, 12, SSD1306_BLACK);
    display.fillCircle(right_eye_x, right_eye_y + ref_eye_height/2 + 4 - offset, 12, SSD1306_BLACK);
    
    display.display();
  }
  delay(1500);
  pkg_Blink();
}

// Package 6: Glitch / Confused
void pkg_Glitch() {
  for(int i = 0; i < 15; i++) {
    left_eye_x = (SCREEN_WIDTH / 2 - ref_eye_width / 2 - ref_space_between_eye / 2) + random(-5, 6);
    left_eye_y = (SCREEN_HEIGHT / 2) + random(-5, 6);
    left_eye_height = ref_eye_height + random(-10, 10);
    left_eye_width = ref_eye_width + random(-5, 5);
    
    right_eye_x = (SCREEN_WIDTH / 2 + ref_eye_width / 2 + ref_space_between_eye / 2) + random(-5, 6);
    right_eye_y = (SCREEN_HEIGHT / 2) + random(-5, 6);
    right_eye_height = ref_eye_height + random(-10, 10);
    right_eye_width = ref_eye_width + random(-5, 5);
    
    draw_eyes();
    delay(30);
  }
  center_eyes();
}

// -----------------------------------------------------------------
// SETUP & LOOP
// -----------------------------------------------------------------

void setup() {
  Serial.begin(115200);
  display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS);
  
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(20, 28);
  display.println(F("SYSTEM READY"));  
  display.display();  
  delay(1500);
  
  center_eyes();
  pkg_Blink();
}

void launch_animation_with_index(int animation_index) {
  switch(animation_index) {
    case 0: center_eyes(); delay(500); break;
    case 1: pkg_Blink(); delay(500); break;
    case 2: pkg_Suspicious(); break;
    case 3: pkg_Angry(); break;
    case 4: pkg_Dizzy(); break;
    case 5: pkg_Happy(); break;
    case 6: pkg_Glitch(); break;
    default: pkg_Blink(); break;
  }
}

void loop() {
  if (demo_mode == 1) {
    launch_animation_with_index(current_animation_index++);
    if (current_animation_index > max_animation_index) {
      current_animation_index = 0;
    }
    delay(1000); // Pause between animations
  }

  if (Serial.available()) {
    String data = Serial.readString();
    data.trim();
    char cmd = data[0];
    
    if (cmd == 'A') {
      demo_mode = 0;
      String arg = data.substring(1, data.length());
      int anim = arg.toInt();
      launch_animation_with_index(anim);
      Serial.print(cmd);
      Serial.print(arg);   
    }
  }
} 
