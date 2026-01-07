import pygame
import random
import sys
import math
from pygame.locals import *

pygame.init()

# Constants
SCREEN_WIDTH = 400
SCREEN_HEIGHT = 600
GRAVITY = 0.5
JUMP_STRENGTH = -8
PIPE_WIDTH = 70
PIPE_GAP = 200
PIPE_SPEED = 3
GROUND_HEIGHT = 100
BIRD_RADIUS = 15
PIPE_SPAWN_DISTANCE = 300

WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
RED = (255, 0, 0)
ORANGE = (255, 165, 0)
YELLOW = (255, 255, 0)
DARK_RED = (139, 0, 0)
BLUE = (0, 120, 255)
SKY_BLUE = (135, 206, 235)
GROUND_COLOR = (222, 184, 135)
CLOUD_WHITE = (248, 248, 255)

screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
pygame.display.set_caption('Flappy Bird - Fire Edition')
clock = pygame.time.Clock()

font_large = pygame.font.SysFont('Arial', 40, bold=True)
font_medium = pygame.font.SysFont('Arial', 30)
font_small = pygame.font.SysFont('Arial', 24)

class Bird:
    def __init__(self):
        self.x = 100
        self.y = SCREEN_HEIGHT // 2
        self.velocity = 0
        self.alive = True
        self.rotation = 0
        self.flap_counter = 0
    
    def update(self):
        if not self.alive:
            return
        
        self.velocity += GRAVITY
        self.y += self.velocity
        
        self.rotation = max(-30, min(self.velocity * 3, 90))
        
        self.flap_counter += 1
        
        if self.y >= SCREEN_HEIGHT - GROUND_HEIGHT - BIRD_RADIUS:
            self.y = SCREEN_HEIGHT - GROUND_HEIGHT - BIRD_RADIUS
            self.alive = False
            self.rotation = 90 
        
        if self.y <= BIRD_RADIUS:
            self.y = BIRD_RADIUS
            self.velocity = 0
    
    def jump(self):
        if self.alive:
            self.velocity = JUMP_STRENGTH
            self.rotation = -30
    
    def draw(self):
        if not self.alive:
            return
        
        bird_surface = pygame.Surface((BIRD_RADIUS * 2, BIRD_RADIUS * 2), pygame.SRCALPHA)
        
        pygame.draw.circle(bird_surface, YELLOW, (BIRD_RADIUS, BIRD_RADIUS), BIRD_RADIUS)
        
        wing_offset = abs(int(math.sin(self.flap_counter * 0.5) * 3))
        pygame.draw.ellipse(bird_surface, ORANGE, 
                          (BIRD_RADIUS - 12, BIRD_RADIUS - 5 + wing_offset, 10, 8))
        
        pygame.draw.circle(bird_surface, BLACK, (BIRD_RADIUS + 8, BIRD_RADIUS - 5), 4)
        pygame.draw.circle(bird_surface, WHITE, (BIRD_RADIUS + 9, BIRD_RADIUS - 6), 1)
        
        pygame.draw.polygon(bird_surface, ORANGE, [
            (BIRD_RADIUS * 2 - 5, BIRD_RADIUS),
            (BIRD_RADIUS * 2 + 10, BIRD_RADIUS - 3),
            (BIRD_RADIUS * 2 + 10, BIRD_RADIUS + 3)
        ])
        
        rotated_bird = pygame.transform.rotate(bird_surface, self.rotation)
        rotated_rect = rotated_bird.get_rect(center=(self.x, self.y))
        
        screen.blit(rotated_bird, rotated_rect.topleft)

class FirePipe:
    def __init__(self, x):
        self.x = x
        self.gap_y = random.randint(150, SCREEN_HEIGHT - GROUND_HEIGHT - 150)
        self.passed = False
        self.pipe_top_height = self.gap_y - PIPE_GAP // 2
        self.pipe_bottom_y = self.gap_y + PIPE_GAP // 2
        self.fire_animation = 0
        self.flame_particles = []
        
        for _ in range(20):
            self.flame_particles.append({
                'x': random.uniform(-10, PIPE_WIDTH + 10),
                'y': random.uniform(-5, 5),
                'size': random.uniform(2, 8),
                'speed': random.uniform(0.5, 2),
                'life': random.uniform(0, 100)
            })
    
    def update(self):
        self.x -= PIPE_SPEED
        self.fire_animation = (self.fire_animation + 1) % 100
        
        for particle in self.flame_particles:
            particle['life'] = (particle['life'] + particle['speed']) % 100
            particle['y'] += random.uniform(-0.5, 0.5)
    
    def draw(self):
        top_pipe_rect = pygame.Rect(self.x, 0, PIPE_WIDTH, self.pipe_top_height)
        bottom_pipe_rect = pygame.Rect(self.x, self.pipe_bottom_y, PIPE_WIDTH, 
                                     SCREEN_HEIGHT - self.pipe_bottom_y)
        
        
        for i in range(PIPE_WIDTH):
            if i < PIPE_WIDTH * 0.3:
                color = YELLOW
            elif i < PIPE_WIDTH * 0.6:
                color = ORANGE
            else:
                color = RED
            
            pygame.draw.rect(screen, color, (self.x + i, 0, 1, self.pipe_top_height))
            pygame.draw.rect(screen, color, (self.x + i, self.pipe_bottom_y, 1, 
                                           SCREEN_HEIGHT - self.pipe_bottom_y))
        
        cap_height = 25
        pygame.draw.rect(screen, DARK_RED, 
                        (self.x - 8, self.pipe_top_height - cap_height, PIPE_WIDTH + 16, cap_height))
        pygame.draw.rect(screen, DARK_RED, 
                        (self.x - 8, self.pipe_bottom_y, PIPE_WIDTH + 16, cap_height))
        
       
        self.draw_flames(self.x, self.pipe_top_height, False)  
        self.draw_flames(self.x, self.pipe_bottom_y, True)     
        
        pygame.draw.rect(screen, (100, 0, 0), top_pipe_rect, 3)
        pygame.draw.rect(screen, (100, 0, 0), bottom_pipe_rect, 3)
    
    def draw_flames(self, pipe_x, pipe_y, is_bottom):
        flame_height = 30
        flame_width = PIPE_WIDTH + 20
        
        for i in range(-10, flame_width - 10, 4):
            wave = math.sin(self.fire_animation * 0.1 + i * 0.3) * 5
            flame_variation = math.sin(self.fire_animation * 0.2 + i * 0.5) * 8
            
            if is_bottom:
                points = [
                    (pipe_x + i, pipe_y),
                    (pipe_x + i + 2, pipe_y - flame_height // 2 + wave),
                    (pipe_x + i + 4, pipe_y - flame_height + flame_variation),
                    (pipe_x + i + 2, pipe_y - flame_height // 3),
                    (pipe_x + i, pipe_y)
                ]
            else:
                points = [
                    (pipe_x + i, pipe_y),
                    (pipe_x + i + 2, pipe_y + flame_height // 2 - wave),
                    (pipe_x + i + 4, pipe_y + flame_height - flame_variation),
                    (pipe_x + i + 2, pipe_y + flame_height // 3),
                    (pipe_x + i, pipe_y)
                ]
            
            flame_color = (
                random.randint(200, 255),  
                random.randint(50, 150),  
                random.randint(0, 50)     
            )
            pygame.draw.polygon(screen, flame_color, points)
        
        for particle in self.flame_particles:
            if is_bottom:
                particle_y = pipe_y - particle['life'] * 0.5
            else:
                particle_y = pipe_y + particle['life'] * 0.5
            
            alpha = 255 * (1 - particle['life'] / 100)
            particle_color = (
                random.randint(200, 255),
                random.randint(100, 200),
                0,
                int(alpha)
            )
            particle_surface = pygame.Surface((int(particle['size']), int(particle['size'])), pygame.SRCALPHA)
            pygame.draw.circle(particle_surface, particle_color, 
                             (int(particle['size']//2), int(particle['size']//2)), 
                             int(particle['size']//2))
            
            screen.blit(particle_surface, 
                       (pipe_x + particle['x'], 
                        particle_y + particle['y']))
    
    def collide(self, bird):
        if not bird.alive:
            return False
        
        bird_circle = (bird.x, bird.y, BIRD_RADIUS)
        
        if (bird.x + BIRD_RADIUS > self.x and 
            bird.x - BIRD_RADIUS < self.x + PIPE_WIDTH and
            bird.y - BIRD_RADIUS < self.pipe_top_height):
            return True
        if (bird.x + BIRD_RADIUS > self.x and 
            bird.x - BIRD_RADIUS < self.x + PIPE_WIDTH and
            bird.y + BIRD_RADIUS > self.pipe_bottom_y):
            return True
        
        flame_margin = 15
        if (bird.x + BIRD_RADIUS > self.x - flame_margin and 
            bird.x - BIRD_RADIUS < self.x + PIPE_WIDTH + flame_margin):
            
            if (bird.y + BIRD_RADIUS > self.pipe_top_height - flame_margin and 
                bird.y - BIRD_RADIUS < self.pipe_top_height + flame_margin):
                return True
            
            if (bird.y + BIRD_RADIUS > self.pipe_bottom_y - flame_margin and 
                bird.y - BIRD_RADIUS < self.pipe_bottom_y + flame_margin):
                return True
        
        return False

class Cloud:
    def __init__(self):
        self.x = SCREEN_WIDTH + random.randint(0, 100)
        self.y = random.randint(50, 200)
        self.speed = random.uniform(0.5, 1.5)
        self.size = random.randint(30, 60)
    
    def update(self):
        self.x -= self.speed
        return self.x < -100
    
    def draw(self):
       
        pygame.draw.circle(screen, CLOUD_WHITE, (int(self.x), int(self.y)), self.size)
        pygame.draw.circle(screen, CLOUD_WHITE, (int(self.x + self.size * 0.8), int(self.y)), int(self.size * 0.8))
        pygame.draw.circle(screen, CLOUD_WHITE, (int(self.x - self.size * 0.8), int(self.y)), int(self.size * 0.8))
        pygame.draw.circle(screen, CLOUD_WHITE, (int(self.x), int(self.y - self.size * 0.5)), int(self.size * 0.7))

class Game:
    def __init__(self):
        self.reset()
        self.high_score = 0
    
    def reset(self):
        self.bird = Bird()
        self.pipes = [FirePipe(SCREEN_WIDTH + 100)]  
        self.score = 0
        self.game_state = "READY"  
        self.clouds = [Cloud() for _ in range(5)]
        self.scroll_x = 0
    
    def update(self):
        self.scroll_x = (self.scroll_x - 0.5) % 50
        
       
        for cloud in self.clouds[:]:
            if cloud.update():
                self.clouds.remove(cloud)
                self.clouds.append(Cloud())
        
        if self.game_state != "PLAYING":
            return
        
        self.bird.update()
        
        pipe_to_remove = None
        
        for pipe in self.pipes:
            pipe.update()
            
            if not pipe.passed and pipe.x + PIPE_WIDTH < self.bird.x:
                pipe.passed = True
                self.score += 1
            
         
            if pipe.collide(self.bird):
                self.bird.alive = False
                self.game_state = "GAME_OVER"
                if self.score > self.high_score:
                    self.high_score = self.score
            if pipe.x < -PIPE_WIDTH:
                pipe_to_remove = pipe
        
        if pipe_to_remove:
            self.pipes.remove(pipe_to_remove)
        
       
        if len(self.pipes) == 0 or self.pipes[-1].x < SCREEN_WIDTH - PIPE_SPAWN_DISTANCE:
            self.pipes.append(FirePipe(SCREEN_WIDTH))
        
        if not self.bird.alive:
            self.game_state = "GAME_OVER"
    
    def draw(self):
        for y in range(SCREEN_HEIGHT):
            ratio = y / SCREEN_HEIGHT
            r = int(20 * (1 - ratio))
            g = int(40 * (1 - ratio))
            b = int(80 * (1 - ratio))
            pygame.draw.line(screen, (r, g, b), (0, y), (SCREEN_WIDTH, y))
        
        
        for i in range(50):
            if random.random() < 0.02:  
                x = random.randint(0, SCREEN_WIDTH)
                y = random.randint(0, SCREEN_HEIGHT - GROUND_HEIGHT - 100)
                size = random.randint(1, 2)
                brightness = random.randint(100, 255)
                pygame.draw.circle(screen, (brightness, brightness, brightness), (x, y), size)
        
       
        for cloud in self.clouds:
            cloud.draw()
        
        for pipe in self.pipes:
            pipe.draw()
        
       
        ground_rect = pygame.Rect(0, SCREEN_HEIGHT - GROUND_HEIGHT, SCREEN_WIDTH, GROUND_HEIGHT)
        pygame.draw.rect(screen, (50, 30, 20), ground_rect)
        
        for i in range(0, SCREEN_WIDTH, 30):
            x_pos = (i + self.scroll_x) % SCREEN_WIDTH
            if random.random() < 0.3:  # Lava cracks
                crack_width = random.randint(3, 8)
                crack_color = (random.randint(200, 255), random.randint(50, 100), 0)
                pygame.draw.rect(screen, crack_color, 
                               (x_pos, SCREEN_HEIGHT - GROUND_HEIGHT, crack_width, 15))
        
        self.bird.draw()
        
        score_text = font_large.render(str(self.score), True, YELLOW)
        score_glow = font_large.render(str(self.score), True, ORANGE)
        score_shadow = font_large.render(str(self.score), True, RED)
        
        for dx, dy in [(0, 0), (2, 2), (-2, -2), (2, -2), (-2, 2)]:
            screen.blit(score_shadow, (SCREEN_WIDTH // 2 - score_text.get_width() // 2 + dx, 52 + dy))
        screen.blit(score_glow, (SCREEN_WIDTH // 2 - score_text.get_width() // 2 + 1, 51))
        screen.blit(score_text, (SCREEN_WIDTH // 2 - score_text.get_width() // 2, 50))
        
        high_score_text = font_small.render(f"High Score: {self.high_score}", True, YELLOW)
        screen.blit(high_score_text, (10, 10))
        
        if self.game_state == "READY":
            ready_text = font_medium.render("Press SPACE to Start!", True, YELLOW)
            screen.blit(ready_text, (SCREEN_WIDTH // 2 - ready_text.get_width() // 2, 200))
            
            instructions = [
                "Press SPACE to Flap",
                "Avoid the FIRE PIPES!",
                "Good Luck!"
            ]
            for i, text in enumerate(instructions):
                inst_text = font_small.render(text, True, ORANGE)
                screen.blit(inst_text, (SCREEN_WIDTH // 2 - inst_text.get_width() // 2, 250 + i * 30))
        
        elif self.game_state == "GAME_OVER":
            
            overlay = pygame.Surface((SCREEN_WIDTH, SCREEN_HEIGHT), pygame.SRCALPHA)
            overlay.fill((0, 0, 0, 128))
            screen.blit(overlay, (0, 0))
            
            game_over_text = font_large.render("Game Over!", True, RED)
            screen.blit(game_over_text, (SCREEN_WIDTH // 2 - game_over_text.get_width() // 2, 150))
            
            score_text = font_medium.render(f"Score: {self.score}", True, YELLOW)
            screen.blit(score_text, (SCREEN_WIDTH // 2 - score_text.get_width() // 2, 220))
            
            restart_text = font_medium.render("Press SPACE to Restart", True, ORANGE)
            screen.blit(restart_text, (SCREEN_WIDTH // 2 - restart_text.get_width() // 2, 280))
            
            high_score_text = font_small.render(f"High Score: {self.high_score}", True, YELLOW)
            screen.blit(high_score_text, (SCREEN_WIDTH // 2 - high_score_text.get_width() // 2, 330))

def main():
    game = Game()
    running = True
    
    while running:
        for event in pygame.event.get():
            if event.type == QUIT:
                running = False
            elif event.type == KEYDOWN:
                if event.key == K_SPACE:
                    if game.game_state == "READY":
                        game.game_state = "PLAYING"
                        game.bird.jump()
                    elif game.game_state == "PLAYING":
                        game.bird.jump()
                    elif game.game_state == "GAME_OVER":
                        game.reset()
                        game.game_state = "READY"
                elif event.key == K_ESCAPE:
                    running = False
        
        game.update()
        game.draw()
        
        pygame.display.flip()
        clock.tick(60)  
    
    pygame.quit()
    sys.exit()

if __name__ == "__main__":
    main()
