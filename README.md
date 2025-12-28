# Evaluaci-n-en-contacto-con-el-docente-Snake_Game.py
import sys
import random
import pygame
import tkinter as tk
import os 
from tkinter import messagebox as nBox

HEIGHT = 800
WIDTH = 800
BLACK = (0, 0, 0)
RED = (225, 0, 122)
PURPLE = (100, 0, 255)
YELLOW = (255, 236, 0)
GREEN = (43, 159, 3)
GRID_SIZE = 20

carpeta_actual = os.path.dirname(os.path.abspath(__file__))

ruta_game = os.path.join(carpeta_actual, "game.png")
ruta_start = os.path.join(carpeta_actual, "press_start.png")

try:
    imagen_fondo_raw = pygame.image.load(ruta_game)
    main_image = pygame.transform.scale(imagen_fondo_raw, (WIDTH, HEIGHT))
    
    imagen_pausa_raw = pygame.image.load(ruta_start)
    pause_image = pygame.transform.scale(imagen_pausa_raw, (200, 200))
    
except FileNotFoundError as e:
    print(f"¡ERROR! No encuentro la imagen: {e.filename}")
    sys.exit()
    
class Snake:
    def __init__(self):
        self.velocity = 20
        self.length = 1
        self.snake_body = [[220, 220], [240, 220]]
        self.actual_movements = random.choice(["right", "left", "down", "up"])
        self.incorrect_movements = {
            "right": ["left"],
            "left": ["right"],
            "up": ["down"],
            "down": ["up"]
        }
        self.best_score = 1
        self.temp_score = 1
        
    def handle_input(self, window):
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
                
            elif event.type == pygame.KEYDOWN:
                key_name = pygame.key.name(event.key)
                
                if event.key == pygame.K_LEFT:
                    if not self.check_valid_movement("left"):
                        self.actual_movements = "left"
                    
                if event.key == pygame.K_RIGHT:
                    if not self.check_valid_movement("right"):
                         self.actual_movements = "right"
                    
                if event.key == pygame.K_UP:
                    if not self.check_valid_movement("up"):
                        self.actual_movements = "up"
                    
                if event.key == pygame.K_DOWN:
                    if not self.check_valid_movement("down"):
                        self.actual_movements = "down"
                        
                if event.key == pygame.K_p:
                    pause_game(window)
        
    def snake_movements(self, window):
        
        if self.actual_movements == "right":
            temp = self.snake_body[0][0] + self.velocity
            x = self.check_bounds(temp, "max_limit")
            self.update_snake(x, "X", window)
            
        elif self.actual_movements == "left":
            temp = self.snake_body[0][0] - self.velocity
            x = self.check_bounds(temp, "min_limit")
            self.update_snake(x, "X", window)
            
        elif self.actual_movements == "up":
            temp = self.snake_body[0][1] - self.velocity
            y = self.check_bounds(temp, "min_limit")
            self.update_snake(y, "Y", window)
            
        elif self.actual_movements == "down":
            temp = self.snake_body[0][1] + self.velocity
            y = self.check_bounds(temp, "max_limit")
            self.update_snake(y, "Y", window)
        
    def update_snake(self, value, key, window):
        if key == "X":
            
            self.snake_body.insert(0, [value, self.snake_body[0][1]])
            self.snake_body.pop()
            self.draw_snake(window)
            
        else:
          
            self.snake_body.insert(0, [self.snake_body[0][0], value])
            self.snake_body.pop()
            self.draw_snake(window)
            
    def draw_snake(self, window):
        for idx, body in enumerate(self.snake_body):
            if idx == 0:
                pygame.draw.rect(window, YELLOW, [body[0], body[1], GRID_SIZE, GRID_SIZE])
            else:
                pygame.draw.rect(window, PURPLE, [body[0], body[1], GRID_SIZE, GRID_SIZE])
                
        self.check_error(window)
        
    def check_valid_movement(self, next_mov):
        if next_mov in self.incorrect_movements.get(self.actual_movements, []):
            return True
        return False
    
    def check_bounds(self, value, limit_type):
        if limit_type == "max_limit":
            if value >= WIDTH:
                return 0
            return value
        elif limit_type == "min_limit":
            if value < 0:
                return WIDTH - GRID_SIZE
            return value
        return value
    
    def get_snake_head(self):
        return self.snake_body[0]
    
    def grow_snake(self, value, window):
        self.snake_body.insert(0, list(value))
        self.draw_snake(window)
            
    def check_error(self, window):
        if self.get_snake_head() in self.snake_body[2:]:
            self.reset()
            
    def reset(self):
        message(self.length)
        self.snake_body = [[220, 220]]
        self.actual_movements = random.choice(["right", "left", "up", "down"])
        
        if self.length > self.temp_score:
            self.temp_score = self.length
            self.best_score = self.length
            
        self.length = 1

def message(score):
    root = tk.Tk()
    root.withdraw()
    nBox.showerror("YOU LOST", f"Your score is: {score}")
    try:
        root.destroy()
    except:
        pass
        
class Food:
    def __init__(self):
        self.food_position = [0, 0]
        self.random_position()
        
    def random_position(self):
        self.food_position = [random.randrange(0, WIDTH, GRID_SIZE), random.randrange(0, HEIGHT, GRID_SIZE)]
        
    def draw_food(self, window):
        pygame.draw.rect(window, RED, [self.food_position[0], self.food_position[1], GRID_SIZE, GRID_SIZE])

class Block:
    def __init__(self):
        self.block_position = (0, 0)
        self.random_position()
        
    def random_position(self):
        self.block_position = [(random.randrange(0, WIDTH, GRID_SIZE), random.randrange(0, HEIGHT, GRID_SIZE)) for i in range(10)]
       
    def draw_block(self, window):
        for i, value in enumerate(self.block_position):
            pygame.draw.rect(window, BLACK, [value[0], value[1], 20, 20])
        
def check_food(snake, food, window):
    if snake.get_snake_head() == food.food_position:
             
        snake.grow_snake(food.food_position, window)
        
        food.random_position()
        food.draw_food(window)
        
        snake.length += 1
        snake.temp_score += 1
        
        if snake.length > snake.best_score:
            snake.best_score += 1 
            
def check_block(snake, block):
    if tuple(snake.get_snake_head()) in block.block_position:
        block.random_position()
        snake.reset()
    
                                       
def draw_grid(window):
    window.fill(GREEN)
    for x in range(0, WIDTH, GRID_SIZE):
        pygame.draw.line(window, BLACK, (x, 0), (x, HEIGHT))
    for y in range(0, HEIGHT, GRID_SIZE):
        pygame.draw.line(window, BLACK, (0, y), (WIDTH, y))

def start_menu(start, window):
    window.blit(main_image, (0, 0))
    window.blit(pause_image, (250, 600))
    pygame.display.update()
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()
            
        elif event.type == pygame.KEYDOWN:
            if event.key:
                return False
            
    return True


def pause_game(window):
    paused = True

    font_pause = pygame.font.SysFont("Helvetica", 80)
    text = font_pause.render("PAUSED", True, RED)
    
    while paused:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
                
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_c: 
                    paused = False
                    
                elif event.key == pygame.K_q:
                    pygame.quit()
                    sys.exit()
        
       
        window.blit(pause_image, (WIDTH//2 - 100, HEIGHT//2))
        
        
        window.blit(text, (WIDTH//2 - 100, HEIGHT//2 - 100))
        
        
        pygame.display.update()

def main():
    pygame.init()
    window = pygame.display.set_mode((WIDTH, HEIGHT)) 
    pygame.display.set_caption("Snake Game")
    
    clock = pygame.time.Clock()
    snake = Snake()
    food = Food()
    block = Block()
    
    game_font = pygame.font.SysFont("Helvetica", 32)
    start = True
    
    while True:
        clock.tick(10)
        
        while start:
            start = start_menu(start, window)
        snake.handle_input(window)
        draw_grid(window)
        snake.snake_movements(window)
        
        check_block(snake, block)
        check_food(snake, food, window)
        
        score = game_font.render(f"Score: {snake.temp_score}", True, BLACK)
        window.blit(score, (5, 0))
        best_score = game_font.render(f"Best Score: {snake.best_score}", True, BLACK)
        window.blit(best_score, (5, 30))
        
        block.draw_block(window)
        
        while True:
            if food.food_position in block.block_position:
                food.random_position()
                
            break
        
        food.draw_food(window)
        pygame.display.update()

if __name__ == "__main__":
    main()
