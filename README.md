import pygame
import pygame_gui
import math
import random
import sys
from typing import List, Tuple, Optional
from pygame_gui.elements import UIButton, UITextEntryLine, UILabel, UIPanel
from pygame_gui.core import ObjectID

class Moba:
    def __init__(self, mob_id: int, position: Tuple[float, float], color: Tuple[int, int, int]):
        self.id = mob_id
        self.position = list(position)
        self.color = color
        self.size = random.randint(25, 40)
        self.head_offset = self.size * 0.3
        self.head_position = [position[0], position[1] - self.head_offset]
        self.speed = [random.uniform(-0.8, 0.8), random.uniform(-0.8, 0.8)]
        self.health = random.randint(50, 100)
        self.max_health = self.health
        self.is_targeted = False
        
    def update(self, screen_width: int, screen_height: int):
        """Atualiza a posição do mob"""
        self.position[0] += self.speed[0]
        self.position[1] += self.speed[1]
        
        # Colisão com bordas
        if self.position[0] < self.size or self.position[0] > screen_width - self.size:
            self.speed[0] *= -1
        if self.position[1] < self.size or self.position[1] > screen_height - self.size:
            self.speed[1] *= -1
            
        # Atualiza posição da cabeça
        self.head_position = [self.position[0], self.position[1] - self.head_offset]
        
    def draw(self, screen: pygame.Surface):
        """Desenha o mob na tela"""
        # Corpo
        pygame.draw.circle(
            screen,
            self.color,
            (int(self.position[0]), int(self.position[1])),
            self.size
        )
        
        # Cabeça
        head_color = (
            min(255, self.color[0] + 50),
            min(255, self.color[1] + 50),
            min(255, self.color[2] + 50)
        )
        pygame.draw.circle(
            screen,
            head_color,
            (int(self.head_position[0]), int(self.head_position[1])),
            self.size // 3
        )
        
        # Barra de vida
        if self.health < self.max_health:
            bar_width = self.size * 2
            bar_height = 6
            bar_x = self.position[0] - bar_width // 2
            bar_y = self.position[1] - self.size - 15
            
            # Fundo da barra
            pygame.draw.rect(
                screen,
                (50, 50, 50),
                (bar_x, bar_y, bar_width, bar_height),
                border_radius=3
            )
            
            # Vida atual
            health_width = (self.health / self.max_health) * bar_width
            health_color = (
                int(255 * (1 - self.health / self.max_health)),
                int(255 * (self.health / self.max_health)),
                0
            )
            pygame.draw.rect(
                screen,
                health_color,
                (bar_x, bar_y, health_width, bar_height),
                border_radius=3
            )
        
        # Destaque se for o alvo
        if self.is_targeted:
            pygame.draw.circle(
                screen,
                (0, 255, 100),
                (int(self.head_position[0]), int(self.head_position[1])),
                self.size // 3 + 8,
                3
            )

class MobaAimbotSystem:
    def __init__(self):
        # Inicialização do Pygame
        pygame.init()
        
        # Configurações da janela
        self.screen_width = 1400
        self.screen_height = 900
        self.screen = pygame.display.set_mode((self.screen_width, self.screen_height), pygame.RESIZABLE)
        pygame.display.set_caption("Sistema de Mira Assistida PvE - Versão Premium")
        
        # Configurações de UI
        self.ui_manager = pygame_gui.UIManager((self.screen_width, self.screen_height))
        
        # Cores do tema profissional
        self.theme_colors = {
            'primary_dark': '#0D1B2A',
            'secondary_dark': '#1B263B',
            'primary_light': '#E0E1DD',
            'accent_blue': '#415A77',
            'accent_hover': '#778DA9',
            'success_green': '#4CAF50',
            'warning_orange': '#FF9800',
            'error_red': '#F44336',
            'border_gray': '#415A77',
            'text_primary': '#E0E1DD',
            'text_secondary': '#778DA9'
        }
        
        # Estado do sistema
        self.aimbot_active = False
        self.detection_circle_radius = 180
        self.current_target: Optional[Moba] = None
        self.camera_position = [self.screen_width // 2, self.screen_height // 2]
        self.smoothness_factor = 0.08
        self.tracking_strength = 0.85
        
        # Lista de mobs
        self.mobs: List[Moba] = []
        self.generate_mobs(8)
        
        # Elementos da UI
        self.setup_ui()
        
        # Fonte personalizada
        try:
            self.title_font = pygame.font.Font(None, 36)
            self.main_font = pygame.font.Font(None, 24)
            self.small_font = pygame.font.Font(None, 20)
        except:
            self.title_font = pygame.font.SysFont('Segoe UI', 36, bold=True)
            self.main_font = pygame.font.SysFont('Segoe UI', 24)
            self.small_font = pygame.font.SysFont('Segoe UI', 20)
        
        # Controle de tempo
        self.clock = pygame.time.Clock()
        self.running = True
        
        # Estatísticas
        self.targets_locked = 0
        self.total_uptime = 0
        self.activation_time = 0
        
    def generate_mobs(self, count: int):
        """Gera mobs aleatórios"""
        colors = [
            (156, 39, 176),   # Roxo
            (33, 150, 243),   # Azul
            (76, 175, 80),    # Verde
            (255, 152, 0),    # Laranja
            (244, 67, 54),    # Vermelho
            (121, 85, 72),    # Marrom
            (63, 81, 181),    # Índigo
            (0, 150, 136)     # Teal
        ]
        
        for i in range(count):
            pos = (
                random.randint(200, self.screen_width - 200),
                random.randint(150, self.screen_height - 150)
            )
            color = random.choice(colors)
            self.mobs.append(Moba(i, pos, color))
    
    def setup_ui(self):
        """Configura os elementos da interface"""
        # Painel lateral esquerdo
        self.side_panel = UIPanel(
            relative_rect=pygame.Rect(0, 0, 350, self.screen_height),
            starting_height=1,
            manager=self.ui_manager
        )
        
        # Logo/Título
        self.title_label = UILabel(
            relative_rect=pygame.Rect(20, 30, 310, 50),
            text="AIMBOT PvE PRO",
            manager=self.ui_manager,
            container=self.side_panel,
            object_id=ObjectID(class_id='@title_text')
        )
        
        # Subtítulo
        self.subtitle_label = UILabel(
            relative_rect=pygame.Rect(20, 85, 310, 40),
            text="Sistema de Mira Assistida para PvE",
            manager=self.ui_manager,
            container=self.side_panel,
            object_id=ObjectID(class_id='@subtitle_text')
        )
        
        # Botão principal
        self.aimbot_button = UIButton(
            relative_rect=pygame.Rect(20, 150, 310, 60),
            text="ATIVAR MIRA ASSISTIDA",
            manager=self.ui_manager,
            container=self.side_panel,
            object_id=ObjectID(class_id='@primary_button')
        )
        
        # Status do sistema
        self.status_panel = UIPanel(
            relative_rect=pygame.Rect(20, 230, 310, 100),
            starting_height=0,
            manager=self.ui_manager,
            container=self.side_panel,
            object_id=ObjectID(class_id='@status_panel')
        )
        
        self.status_label = UILabel(
            relative_rect=pygame.Rect(10, 10, 290, 30),
            text="STATUS: INATIVO",
            manager=self.ui_manager,
            container=self.status_panel,
            object_id=ObjectID(class_id='@status_text')
        )
        
        self.target_label = UILabel(
            relative_rect=pygame.Rect(10, 45, 290, 20),
            text="Alvo: Nenhum",
            manager=self.ui_manager,
            container=self.status_panel,
            object_id=ObjectID(class_id='@info_text')
        )
        
        self.distance_label = UILabel(
            relative_rect=pygame.Rect(10, 70, 290, 20),
            text="Distância: -",
            manager=self.ui_manager,
            container=self.status_panel,
            object_id=ObjectID(class_id='@info_text')
        )
        
        # Controles de configuração
        self.config_panel = UIPanel(
            relative_rect=pygame.Rect(20, 350, 310, 200),
            starting_height=0,
            manager=self.ui_manager,
            container=self.side_panel,
            object_id=ObjectID(class_id='@config_panel')
        )
        
        self.config_title = UILabel(
            relative_rect=pygame.Rect(10, 10, 290, 30),
            text="CONFIGURAÇÕES",
            manager=self.ui_manager,
            container=self.config_panel,
            object_id=Object_id(class_id='@section_title')
        )
        
        # Sensibilidade
        self.sensitivity_label = UILabel(
            relative_rect=pygame.Rect(10, 50, 140, 30),
            text="Suavidade:",
            manager=self.ui_manager,
            container=self.config_panel,
            object_id=ObjectID(class_id='@config_label')
        )
        
        self.sensitivity_input = UITextEntryLine(
            relative_rect=pygame.Rect(160, 50, 140, 35),
            manager=self.ui_manager,
            container=self.config_panel,
            object_id=ObjectID(class_id='@text_input')
        )
        self.sensitivity_input.set_text("0.08")
        
        # Raio de detecção
        self.radius_label = UILabel(
            relative_rect=pygame.Rect(10, 95, 140, 30),
            text="Raio:",
            manager=self.ui_manager,
            container=self.config_panel,
            object_id=ObjectID(class_id='@config_label')
        )
        
        self.radius_input = UITextEntryLine(
            relative_rect=pygame.Rect(160, 95, 140, 35),
            manager=self.ui_manager,
            container=self.config_panel,
            object_id=ObjectID(class_id='@text_input')
        )
        self.radius_input.set_text("180")
        
        # Estatísticas
        self.stats_panel = UIPanel(
            relative_rect=pygame.Rect(20, 570, 310, 120),
            starting_height=0,
            manager=self.ui_manager,
            container=self.side_panel,
            object_id=ObjectID(class_id='@stats_panel')
        )
        
        self.stats_title = UILabel(
            relative_rect=pygame.Rect(10, 10, 290, 30),
            text="ESTATÍSTICAS",
            manager=self.ui_manager,
            container=self.stats_panel,
            object_id=ObjectID(class_id='@section_title')
        )
        
        self.stats_locked = UILabel(
            relative_rect=pygame.Rect(10, 45, 290, 25),
            text="Alvos travados: 0",
            manager=self.ui_manager,
            container=self.stats_panel,
            object_id=ObjectID(class_id='@info_text')
        )
        
        self.stats_uptime = UILabel(
            relative_rect=pygame.Rect(10, 75, 290, 25),
            text="Tempo ativo: 0s",
            manager=self.ui_manager,
            container=self.stats_panel,
            object_id=ObjectID(class_id='@info_text')
        )
        
        # Painel de informações inferior
        self.info_panel = UIPanel(
            relative_rect=pygame.Rect(350, self.screen_height - 50, self.screen_width - 350, 50),
            starting_height=1,
            manager=self.ui_manager
        )
        
        self.info_text = UILabel(
            relative_rect=pygame.Rect(20, 10, self.screen_width - 390, 30),
            text="Sistema para treino PvE | Não competitivo | Uso educacional",
            manager=self.ui_manager,
            container=self.info_panel,
            object_id=ObjectID(class_id='@footer_text')
        )
    
    def draw_detection_circle(self):
        """Desenha o círculo de detecção no centro da tela"""
        center_x = self.screen_width // 2
        center_y = self.screen_height // 2
        
        # Círculo externo animado
        pulse_factor = abs(math.sin(pygame.time.get_ticks() * 0.002)) * 0.1 + 0.9
        current_radius = self.detection_circle_radius * pulse_factor
        
        # Círculo de fundo translúcido
        overlay = pygame.Surface((current_radius * 2, current_radius * 2), pygame.SRCALPHA)
        pygame.draw.circle(
            overlay,
            (*pygame.Color(self.theme_colors['accent_blue'])[:3], 20),
            (current_radius, current_radius),
            current_radius
        )
        self.screen.blit(overlay, (center_x - current_radius, center_y - current_radius))
        
        # Borda do círculo
        pygame.draw.circle(
            self.screen,
            pygame.Color(self.theme_colors['accent_blue']),
            (center_x, center_y),
            current_radius,
            3
        )
        
        # Cruz de mira
        cross_size = 20
        pygame.draw.line(
            self.screen,
            pygame.Color(self.theme_colors['success_green']),
            (center_x - cross_size, center_y),
            (center_x + cross_size, center_y),
            3
        )
        pygame.draw.line(
            self.screen,
            pygame.Color(self.theme_colors['success_green']),
            (center_x, center_y - cross_size),
            (center_x, center_y + cross_size),
            3
        )
        
        # Círculo central
        pygame.draw.circle(
            self.screen,
            pygame.Color(self.theme_colors['success_green']),
            (center_x, center_y),
            5
        )
    
    def check_target_in_range(self) -> Optional[Moba]:
        """Verifica se algum mob está dentro do círculo de detecção"""
        center_x = self.screen_width // 2
        center_y = self.screen_height // 2
        
        for mob in self.mobs:
            distance = math.sqrt(
                (mob.head_position[0] - center_x) ** 2 +
                (mob.head_position[1] - center_y) ** 2
            )
            
            if distance <= self.detection_circle_radius:
                return mob
        
        return None
    
    def smooth_track_target(self, target_head: Tuple[float, float]):
        """Move suavemente a câmera em direção ao alvo"""
        target_x, target_y = target_head
        
        # Interpolação suave usando easing
        dx = target_x - self.camera_position[0]
        dy = target_y - self.camera_position[1]
        
        # Aplica suavidade progressiva
        self.camera_position[0] += dx * self.smoothness_factor * self.tracking_strength
        self.camera_position[1] += dy * self.smoothness_factor * self.tracking_strength
        
        # Atualiza informações na UI
        distance = math.sqrt(dx ** 2 + dy ** 2)
        angle = math.degrees(math.atan2(dy, dx))
        
        self.target_label.set_text(f"Alvo: Moba {self.current_target.id + 1}")
        self.distance_label.set_text(f"Distância: {distance:.1f}px | Ângulo: {angle:.0f}°")
    
    def draw_tracking_line(self):
        """Desenha a linha de tracking da câmera até o alvo"""
        if self.current_target and self.current_target.is_targeted:
            # Linha principal
            pygame.draw.line(
                self.screen,
                pygame.Color(self.theme_colors['success_green']),
                (self.screen_width // 2, self.screen_height // 2),
                (int(self.camera_position[0]), int(self.camera_position[1])),
                3
            )
            
            # Ponto de foco da câmera
            pygame.draw.circle(
                self.screen,
                pygame.Color(self.theme_colors['warning_orange']),
                (int(self.camera_position[0]), int(self.camera_position[1])),
                10,
                2
            )
            
            # Indicador de força de tracking
            track_length = math.sqrt(
                (self.camera_position[0] - self.screen_width // 2) ** 2 +
                (self.camera_position[1] - self.screen_height // 2) ** 2
            )
            
            if track_length > 50:  # Só mostra se estiver longe o suficiente
                strength = min(1.0, track_length / 200)
                indicator_color = (
                    int(255 * (1 - strength)),
                    int(255 * strength),
                    0
                )
                
                # Indicador visual
                indicator_size = 15 + int(strength * 10)
                pygame.draw.circle(
                    self.screen,
                    indicator_color,
                    (int(self.camera_position[0]), int(self.camera_position[1])),
                    indicator_size,
                    2
                )
    
    def update_mobs(self):
        """Atualiza todos os mobs"""
        for mob in self.mobs:
            mob.update(self.screen_width, self.screen_height)
            mob.is_targeted = (mob == self.current_target)
            
            # Reduz vida aleatoriamente (simulação de dano)
            if random.random() < 0.005:  # 0.5% de chance por frame
                mob.health = max(0, mob.health - random.randint(5, 15))
    
    def draw_mobs(self):
        """Desenha todos os mobs"""
        for mob in self.mobs:
            mob.draw(self.screen)
    
    def handle_events(self):
        """Processa eventos do sistema"""
        time_delta = self.clock.tick(60) / 1000.0
        
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                self.running = False
            
            elif event.type == pygame.VIDEORESIZE:
                self.screen_width = event.w
                self.screen_height = event.h
                self.screen = pygame.display.set_mode((self.screen_width, self.screen_height), pygame.RESIZABLE)
                self.ui_manager.set_window_resolution((self.screen_width, self.screen_height))
            
            elif event.type == pygame.USEREVENT:
                if event.user_type == pygame_gui.UI_BUTTON_PRESSED:
                    if event.ui_element == self.aimbot_button:
                        self.toggle_aimbot()
                
                elif event.user_type == pygame_gui.UI_TEXT_ENTRY_FINISHED:
                    if event.ui_element == self.sensitivity_input:
                        self.update_sensitivity()
                    elif event.ui_element == self.radius_input:
                        self.update_radius()
            
            self.ui_manager.process_events(event)
        
        return time_delta
    
    def toggle_aimbot(self):
        """Ativa/desativa o sistema de aimbot"""
        self.aimbot_active = not self.aimbot_active
        
        if self.aimbot_active:
            self.aimbot_button.set_text("DESATIVAR MIRA ASSISTIDA")
            self.status_label.set_text("STATUS: ATIVO")
            self.activation_time = pygame.time.get_ticks()
        else:
            self.aimbot_button.set_text("ATIVAR MIRA ASSISTIDA")
            self.status_label.set_text("STATUS: INATIVO")
            self.current_target = None
            self.target_label.set_text("Alvo: Nenhum")
            self.distance_label.set_text("Distância: -")
    
    def update_sensitivity(self):
        """Atualiza a sensibilidade do tracking"""
        try:
            value = float(self.sensitivity_input.get_text())
            if 0.01 <= value <= 0.5:
                self.smoothness_factor = value
            else:
                self.sensitivity_input.set_text(f"{self.smoothness_factor:.3f}")
        except ValueError:
            self.sensitivity_input.set_text(f"{self.smoothness_factor:.3f}")
    
    def update_radius(self):
        """Atualiza o raio de detecção"""
        try:
            value = int(self.radius_input.get_text())
            if 50 <= value <= 500:
                self.detection_circle_radius = value
            else:
                self.radius_input.set_text(str(self.detection_circle_radius))
        except ValueError:
            self.radius_input.set_text(str(self.detection_circle_radius))
    
    def update_statistics(self, time_delta: float):
        """Atualiza as estatísticas do sistema"""
        if self.aimbot_active:
            self.total_uptime += time_delta
            self.stats_uptime.set_text(f"Tempo ativo: {int(self.total_uptime)}s")
        
        if self.current_target and not self.current_target.is_targeted:
            self.current_target.is_targeted = True
            self.targets_locked += 1
            self.stats_locked.set_text(f"Alvos travados: {self.targets_locked}")
    
    def draw_background(self):
        """Desenha o fundo com gradiente"""
        # Área principal do jogo
        game_area = pygame.Rect(350, 0, self.screen_width - 350, self.screen_height - 50)
        
        # Gradiente simples
        pygame.draw.rect(
            self.screen,
            pygame.Color(self.theme_colors['primary_dark']),
            game_area
        )
        
        # Grid sutil para profundidade
        grid_size = 50
        for x in range(350, self.screen_width, grid_size):
            pygame.draw.line(
                self.screen,
                pygame.Color(self.theme_colors['border_gray'] + '40'),
                (x, 0),
                (x, self.screen_height - 50),
                1
            )
        
        for y in range(0, self.screen_height - 50, grid_size):
            pygame.draw.line(
                self.screen,
                pygame.Color(self.theme_colors['border_gray'] + '40'),
                (350, y),
                (self.screen_width, y),
                1
            )
    
    def run(self):
        """Loop principal do sistema"""
        while self.running:
            time_delta = self.handle_events()
            
            # Atualiza mobs
            self.update_mobs()
            
            # Lógica do aimbot
            if self.aimbot_active:
                target = self.check_target_in_range()
                
                if target and target.health > 0:
                    if self.current_target != target:
                        self.current_target = target
                    
                    self.smooth_track_target(target.head_position)
                else:
                    self.current_target = None
                    self.target_label.set_text("Alvo: Nenhum")
                    self.distance_label.set_text("Distância: -")
            
            # Atualiza estatísticas
            self.update_statistics(time_delta)
            
            # Atualiza UI
            self.ui_manager.update(time_delta)
            
            # Renderização
            self.screen.fill(pygame.Color(self.theme_colors['secondary_dark']))
            
            # Desenha fundo
            self.draw_background()
            
            # Desenha elementos do jogo
            if self.aimbot_active:
                self.draw_detection_circle()
            
            self.draw_mobs()
            
            if self.aimbot_active and self.current_target:
                self.draw_tracking_line()
            
            # Desenha UI
            self.ui_manager.draw_ui(self.screen)
            
            # FPS Counter (discreto)
            fps_text = self.small_font.render(
                f"FPS: {int(self.clock.get_fps())}",
                True,
                pygame.Color(self.theme_colors['text_secondary'])
            )
            self.screen.blit(fps_text, (self.screen_width - 100, self.screen_height - 40))
            
            pygame.display.flip()
        
        pygame.quit()
        sys.exit()

# Tema CSS para pygame_gui (theme.json)
"""
{
    "@title_text": {
        "colours": {
            "normal_text": "#E0E1DD"
        },
        "font": {
            "name": "segoeui",
            "size": 32,
            "bold": true
        },
        "misc": {
            "text_shadow": true,
            "text_shadow_color": "#00000080",
            "text_shadow_size": 2
        }
    },
    
    "@subtitle_text": {
        "colours": {
            "normal_text": "#778DA9"
        },
        "font": {
            "name": "segoeui",
            "size": 18
        }
    },
    
    "@primary_button": {
        "colours": {
            "normal_bg": "#415A77",
            "normal_text": "#E0E1DD",
            "hovered_bg": "#778DA9",
            "hovered_text": "#FFFFFF",
            "active_bg": "#1B263B",
            "active_text": "#FFFFFF",
            "disabled_bg": "#2D3748",
            "disabled_text": "#718096"
        },
        "font": {
            "name": "segoeui",
            "size": 18,
            "bold": true
        },
        "shape": "rounded_rectangle",
        "shape_corner_radius": "10",
        "border_width": "0",
        "misc": {
            "shadow": true,
            "shadow_color": "#00000040",
            "shadow_width": 4
        },
        "transitions": {
            "normal_bg": {
                "time": 0.2,
                "curve": "ease_out"
            },
            "hovered_bg": {
                "time": 0.1,
                "curve": "ease_in"
            }
        }
    },
    
    "@status_panel": {
        "colours": {
            "normal_bg": "#1B263B"
        },
        "shape": "rounded_rectangle",
        "shape_corner_radius": "8",
        "border_width": "2",
        "border_colour": "#415A77"
    },
    
    "@config_panel": {
        "colours": {
            "normal_bg": "#1B263B"
        },
        "shape": "rounded_rectangle",
        "shape_corner_radius": "8",
        "border_width": "2",
        "border_colour": "#415A77"
    },
    
    "@stats_panel": {
        "colours": {
            "normal_bg": "#1B263B"
        },
        "shape": "rounded_rectangle",
        "shape_corner_radius": "8",
        "border_width": "2",
        "border_colour": "#415A77"
    },
    
    "@status_text": {
        "colours": {
            "normal_text": "#4CAF50"
        },
        "font": {
            "name": "segoeui",
            "size": 20,
            "bold": true
        }
    },
    
    "@info_text": {
        "colours": {
            "normal_text": "#E0E1DD"
        },
        "font": {
            "name": "segoeui",
            "size": 16
        }
    },
    
    "@section_title": {
        "colours": {
            "normal_text": "#778DA9"
        },
        "font": {
            "name": "segoeui",
            "size": 18,
            "bold": true
        }
    },
    
    "@config_label": {
        "colours": {
            "normal_text": "#E0E1DD"
        },
        "font": {
            "name": "segoeui",
            "size": 16
        }
    },
    
    "@text_input": {
        "colours": {
            "normal_bg": "#0D1B2A",
            "normal_text": "#E0E1DD",
            "normal_border": "#415A77",
            "focused_bg": "#0D1B2A",
            "focused_text": "#FFFFFF",
            "focused_border": "#4CAF50",
            "selected_bg": "#415A77",
            "selected_text": "#FFFFFF"
        },
        "font": {
            "name": "segoeui",
            "size": 16
        },
        "shape": "rounded_rectangle",
        "shape_corner_radius": "6",
        "border_width": "2",
        "padding": "5"
    },
    
    "@footer_text": {
        "colours": {
            "normal_text": "#778DA9"
        },
        "font": {
            "name": "segoeui",
            "size": 14
        }
    },
    
    "defaults": {
        "colours": {
            "dark_bg": "#0D1B2A",
            "normal_bg": "#1B263B"
        }
    }
}
"""

if __name__ == "__main__":
    # Nota: Salve o tema CSS acima como 'theme.json' e carregue no UIManager
    # Para usar: manager = pygame_gui.UIManager((width, height), 'theme.json')
    
    print("=" * 60)
    print("SISTEMA DE MIRA ASSISTIDA PVE - VERSÃO PREMIUM")
    print("=" * 60)
    print("Instruções:")
    print("1. Clique em 'ATIVAR MIRA ASSISTIDA' para iniciar")
    print("2. Mova os mobs para dentro do círculo central")
    print("3. A câmera seguirá automaticamente a cabeça do mob")
    print("4. Ajuste sensibilidade e raio conforme necessário")
    print("=" * 60)
    
    system = MobaAimbotSystem()
    system.run()
