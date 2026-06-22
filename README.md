# Robô Swerve 2026 - Manual Completo FRC

**Equipe:** Manna Roosters  
**Linguagem:** Java  
**Framework:** WPILib  
**Tipo de Chassi:** Swerve Drive (Omnidirecional)

---

## 📋 Índice

1. [Visão Geral](#visão-geral)
2. [Requisitos de Hardware](#requisitos-de-hardware)
3. [Setup e Instalação](#setup-e-instalação)
4. [Estrutura do Projeto](#estrutura-do-projeto)
5. [Arquitetura do Código](#arquitetura-do-código)
6. [Diagrama de Módulos](#diagrama-de-módulos)
7. [Compilação e Execução](#compilação-e-execução)
8. [Calibração e Configuração](#calibração-e-configuração)
9. [Troubleshooting](#troubleshooting)
10. [Referências](#referências)

---

## 🎯 Visão Geral

Este projeto implementa um **Swerve Drive** para robôs FRC. Um Swerve Drive permite que o robô:
- ✅ Se mova em qualquer direção (frente, trás, lateral) simultaneamente
- ✅ Rotacione independentemente enquanto se move
- ✅ Tenha controle total da orientação (field-relative)
- ✅ Seja ágil e manobráve em campos de competição

### Componentes Principais
- **DriveTrain.java**: Gerencia a cinemática swerve e odometria
- **SwerveModule.java**: Controla um único módulo (roda) com motor de tração e rotação
- **Robot.java**: Lógica principal do robô e entrada do gamepad

---

## 🔧 Requisitos de Hardware

### Motores e Atuadores
- **4x REV Spark Max** ou PWM Motor Controllers (para tração das rodas)
- **4x REV Spark Max** ou PWM Motor Controllers (para rotação das rodas)
- **4x Encoders Rotativos** (mínimo 4096 PPR recomendado)
- **4x Encoders Rotativos** (para rotação dos módulos)

### Sensores
- **1x Sensor Inercial (IMU)** - REV Hub integrado ou similar
  - Usado para saber a orientação do robô no campo

### Conceitos de Posição
```
        FRENTE
    FL -------- FR
    |           |
    |  ROBÔ     |
    |           |
    BL -------- BR
        TRÁS

FL = Front Left   (Frente-Esquerda)
FR = Front Right  (Frente-Direita)
BL = Back Left    (Trás-Esquerda)
BR = Back Right   (Trás-Direita)
```

---

## 📦 Setup e Instalação

### Pré-requisitos
- JDK 17 ou superior
- Gradle 8.x
- VS Code com extensão WPILib
- Biblioteca WPILib 2025+ (ou versão correspondente)

### Passos

1. **Clone o repositório**
   ```bash
   git clone https://github.com/jeangomespereira-lab/roboswerve2026.git
   cd roboswerve2026
   ```

2. **Configure o WPILib no VS Code**
   - Pressione `Ctrl+Shift+P` e procure por "WPILib"
   - Selecione "WPILib: Create a new project"
   - Ou use um workspace WPILib existente

3. **Instale as dependências**
   ```bash
   ./gradlew build
   ```

4. **Conecte ao RoboRIO**
   - Certifique-se de que o roboRIO está conectado via USB ou Ethernet
   - Configure o endereço IP do roboRIO

---

## 📁 Estrutura do Projeto

```
roboswerve2026/
├── README.md
├── build.gradle
├── settings.gradle
└── src/
    ├── main/
    │   └── java/
    │       └── org/wpilib/examples/swervebot/
    │           ├── Robot.java          (Classe principal)
    │           ├── DriveTrain.java      (Controle do chassi)
    │           └── SwerveModule.java    (Controle de uma roda)
    └── test/
        └── java/
            └── [testes unitários]
```

---

## 🏗️ Arquitetura do Código

### Diagrama de Módulos

```
┌─────────────────────────────────────┐
│         Robot.java (Main)           │
│  - Lê gamepad                       │
│  - Chama swerve.drive()             │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│      DriveTrain.java (Controle)     │
│  - Cinemática do Swerve             │
│  - Odometria                        │
│  - Controla 4 módulos               │
└───────┬───────────────┬───────────┬─┘
        │               │           │
   ▼    ▼    ▼    ▼
┌──────────────────────────────────────┐
│  SwerveModule.java (Execução)        │
│  - Motor de tração + Encoder         │
│  - Motor de rotação + Encoder        │
│  - PID controllers                   │
│  - Feedforward                       │
└──────────────────────────────────────┘
```

---

## 📝 Explicação Linha por Linha

### 📁 DriveTrain.java

Este arquivo é responsável por gerenciar todo o sistema de tração swerve do robô, incluindo a cinemática, odometria e controle dos módulos.

### Cabeçalho e Imports

```java
// Copyright (c) FIRST and other WPILib contributors.
// Open Source Software; you can modify and/or share it under the terms of
// the WPILib BSD license file in the root directory of this project.
```
- **Linhas 1-3**: Comentários de copyright indicando que é um projeto WPILib (biblioteca FRC da FIRST).

```java
package org.wpilib.examples.swervebot;
```
- **Linha 5**: Define o pacote Java do projeto como `org.wpilib.examples.swervebot`. Todos os arquivos neste pacote podem se referenciar sem importações adicionais.

```java
import org.wpilib.hardware.imu.OnboardIMU;
import org.wpilib.math.geometry.Translation2d;
import org.wpilib.math.kinematics.ChassisVelocities;
import org.wpilib.math.kinematics.SwerveDriveKinematics;
import org.wpilib.math.kinematics.SwerveDriveOdometry;
import org.wpilib.math.kinematics.SwerveModulePosition;
```
- **Linhas 7-12**: Importações de classes necessárias:
  - `OnboardIMU`: Sensor inercial embutido para medir a rotação do robô
  - `Translation2d`: Representa uma posição em 2D
  - `ChassisVelocities`: Armazena as velocidades do chassi (x, y, rotação)
  - `SwerveDriveKinematics`: Calcula as velocidades necessárias para cada módulo
  - `SwerveDriveOdometry`: Rastreia a posição do robô no campo
  - `SwerveModulePosition`: Armazena a posição de um módulo swerve

### Declaração da Classe

```java
public class Drivetrain {
```
- **Linha 14**: Declara a classe pública `Drivetrain` que será usada para controlar todo o sistema de tração.

### Constantes de Movimento Máximo

```java
public static final double kMaxVelocity = 3.0; // 3 metros por segundo
public static final double kMaxAngularVelocity = Math.PI; // 1/2 rotação por segundo
```
- **Linhas 15-16**: Define constantes globais:
  - `kMaxVelocity`: Velocidade máxima linear do robô (3 m/s)
  - `kMaxAngularVelocity`: Velocidade máxima de rotação (π radianos/segundo = meia volta/segundo)

### Localizações dos Módulos Swerve

```java
private final Translation2d frontLeftLocation = new Translation2d(0.381, 0.381);
private final Translation2d frontRightLocation = new Translation2d(0.381, -0.381);
private final Translation2d backLeftLocation = new Translation2d(-0.381, 0.381);
private final Translation2d backRightLocation = new Translation2d(-0.381, -0.381);
```
- **Linhas 18-21**: Define as posições relativas dos 4 módulos swerve em metros (distância do centro do robô):
  - `frontLeftLocation`: Frente-esquerda em (0.381, 0.381) m
  - `frontRightLocation`: Frente-direita em (0.381, -0.381) m
  - `backLeftLocation`: Trás-esquerda em (-0.381, 0.381) m
  - `backRightLocation`: Trás-direita em (-0.381, -0.381) m

### Criação dos Módulos Swerve

```java
private final SwerveModule frontLeft = new SwerveModule(1, 2, 0, 1, 2, 3);
private final SwerveModule frontRight = new SwerveModule(3, 4, 4, 5, 6, 7);
private final SwerveModule backLeft = new SwerveModule(5, 6, 8, 9, 10, 11);
private final SwerveModule backRight = new SwerveModule(7, 8, 12, 13, 14, 15);
```
- **Linhas 23-26**: Cria 4 instâncias de `SwerveModule`, cada uma com 6 parâmetros:
  - 1º parâmetro: Porta PWM do motor de tração
  - 2º parâmetro: Porta PWM do motor de rotação
  - 3º-4º parâmetros: Canais A e B do encoder de tração
  - 5º-6º parâmetros: Canais A e B do encoder de rotação

### Sensor Inercial

```java
private final OnboardIMU imu = new OnboardIMU(OnboardIMU.MountOrientation.FLAT);
```
- **Linha 28**: Cria uma instância do sensor inercial (IMU) com orientação plana (FLAT), usado para medir a rotação do robô.

### Cinemática do Swerve

```java
private final SwerveDriveKinematics kinematics =
    new SwerveDriveKinematics(
        frontLeftLocation, frontRightLocation, backLeftLocation, backRightLocation);
```
- **Linhas 30-33**: Cria objeto de cinemática que calcula como converter as velocidades do chassi (x, y, ω) em velocidades de cada módulo. Usa as 4 localizações dos módulos como parâmetros.

### Odometria

```java
private final SwerveDriveOdometry odometry =
    new SwerveDriveOdometry(
        kinematics,
        imu.getRotation2d(),
        new SwerveModulePosition[] {
          frontLeft.getPosition(),
          frontRight.getPosition(),
          backLeft.getPosition(),
          backRight.getPosition()
        });
```
- **Linhas 35-44**: Cria objeto de odometria que rastreia a posição do robô no campo:
  - Usa a cinemática para cálculos
  - Inicializa com a rotação atual do IMU
  - Passa um array com as posições iniciais dos 4 módulos

### Construtor

```java
public Drivetrain() {
  imu.resetYaw();
}
```
- **Linhas 46-48**: Construtor da classe:
  - `imu.resetYaw()`: Reseta o ângulo de guinada (yaw) do IMU para 0 graus quando o robô é criado.

### Método de Tração com Joystick

```java
public void drive(
    double xVelocity, double yVelocity, double rot, boolean fieldRelative, double period) {
```
- **Linhas 53-54**: Assinatura do método `drive()` que recebe:
  - `xVelocity`: Velocidade para frente/trás (m/s)
  - `yVelocity`: Velocidade para esquerda/direita (m/s)
  - `rot`: Velocidade de rotação (rad/s)
  - `fieldRelative`: Se `true`, as velocidades são relativas ao campo; se `false`, relativas ao robô
  - `period`: Tempo desde a última chamada (segundos)

```java
var chassisVelocities = new ChassisVelocities(xVelocity, yVelocity, rot);
```
- **Linha 55**: Cria um objeto contendo as velocidades do chassi em coordenadas de entrada.

```java
if (fieldRelative) {
  chassisVelocities = chassisVelocities.toRobotRelative(imu.getRotation2d());
}
```
- **Linhas 56-58**: Se as velocidades são relativas ao campo:
  - Converte-as para coordenadas relativas ao robô usando a rotação atual do IMU.
  - Por exemplo, se disser "vá para frente" no campo, o robô girará essa velocidade para a frente do robô.

```java
chassisVelocities = chassisVelocities.discretize(period);
```
- **Linha 59**: Discretiza as velocidades para o período de tempo atual, preparando para cálculos.

```java
var velocities =
    SwerveDriveKinematics.desaturateWheelVelocities(
        kinematics.toWheelVelocities(chassisVelocities), kMaxVelocity);
```
- **Linhas 61-63**: Converte as velocidades do chassi em velocidades de cada roda:
  - `kinematics.toWheelVelocities()`: Calcula velocidades para cada módulo
  - `desaturateWheelVelocities()`: Se algum módulo ultrapassaria a velocidade máxima, reduz proporcialmente todos para não exceder `kMaxVelocity`

```java
frontLeft.setDesiredVelocity(velocities[0]);
frontRight.setDesiredVelocity(velocities[1]);
backLeft.setDesiredVelocity(velocities[2]);
backRight.setDesiredVelocity(velocities[3]);
```
- **Linhas 65-68**: Envia as velocidades calculadas para cada módulo swerve.

### Atualização de Odometria

```java
public void updateOdometry() {
  odometry.update(
      imu.getRotation2d(),
      new SwerveModulePosition[] {
        frontLeft.getPosition(),
        frontRight.getPosition(),
        backLeft.getPosition(),
        backRight.getPosition()
      });
}
```
- **Linhas 71-80**: Método que atualiza a posição rastreada do robô:
  - `odometry.update()`: Atualiza a posição interna baseada na rotação atual do IMU e nas posições dos módulos
  - Deve ser chamado periodicamente para manter a posição sincronizada

---

## 📁 Robot.java

Este arquivo contém a classe principal do robô que herda de `TimedRobot` (classe da FRC) e coordena todo o ciclo de vida do robô.

### Cabeçalho e Imports

```java
package org.wpilib.examples.swervebot;

import org.wpilib.driverstation.Gamepad;
import org.wpilib.framework.TimedRobot;
import org.wpilib.math.filter.SlewRateLimiter;
import org.wpilib.math.util.MathUtil;
```
- **Linha 5**: Mesmo pacote que os outros arquivos
- **Linhas 7-10**: Importações:
  - `Gamepad`: Classe para ler entradas do controle do motorista
  - `TimedRobot`: Classe base que executa código periodicamente
  - `SlewRateLimiter`: Limita a taxa de mudança de um valor (suaviza entradas)
  - `MathUtil`: Utilitários matemáticos

### Declaração e Atributos

```java
public class Robot extends TimedRobot {
  private final Gamepad controller = new Gamepad(0);
  private final Drivetrain swerve = new Drivetrain();
```
- **Linha 12**: A classe `Robot` herda de `TimedRobot`, recebendo todos os métodos do ciclo de vida do robô
- **Linha 13**: Cria um controle (gamepad) no porta 0 (primeira entrada USB)
- **Linha 14**: Cria uma instância da classe `Drivetrain` para controlar o chassi swerve

### Limitadores de Taxa de Mudança

```java
private final SlewRateLimiter xVelocityLimiter = new SlewRateLimiter(3);
private final SlewRateLimiter yVelocityLimiter = new SlewRateLimiter(3);
private final SlewRateLimiter rotLimiter = new SlewRateLimiter(3);
```
- **Linhas 16-18**: Cria 3 limitadores de taxa de mudança (slew rate limiters):
  - Cada um com taxa de 3 (pode mudar 3 unidades por segundo)
  - Suaviza as entradas do joystick para tornar o robô mais controlável
  - Evita mudanças muito bruscas de direção ou aceleração

### Período Autônomo

```java
@Override
public void autonomousPeriodic() {
  driveWithJoystick(false);
  swerve.updateOdometry();
}
```
- **Linhas 20-23**: Método chamado periodicamente durante o período autônomo:
  - `driveWithJoystick(false)`: Executa tração com joystick em modo relativo ao robô (não ao campo)
  - `swerve.updateOdometry()`: Atualiza a posição estimada do robô no campo

### Período Teleoperado

```java
@Override
public void teleopPeriodic() {
  driveWithJoystick(true);
}
```
- **Linhas 25-27**: Método chamado periodicamente durante o período teleoperado (controle do motorista):
  - `driveWithJoystick(true)`: Executa tração com joystick em modo relativo ao campo

### Método Auxiliar de Tração

```java
private void driveWithJoystick(boolean fieldRelative) {
```
- **Linha 29**: Método privado que lê o joystick e comanda o robô a se mover.

### Leitura da Velocidade X (Frente/Trás)

```java
final var xVelocity =
    -xVelocityLimiter.calculate(MathUtil.applyDeadband(controller.getLeftY(), 0.02))
        * Drivetrain.kMaxVelocity;
```
- **Linhas 31-33**: Calcula a velocidade para frente/trás:
  - `controller.getLeftY()`: Lê a posição vertical do joystick esquerdo (-1 a 1)
  - `MathUtil.applyDeadband(..., 0.02)`: Ignora pequenas variações (menos de 0.02) para evitar "drift"
  - Sinal negativo (`-`): Inverte porque joystick para frente retorna valor negativo, mas queremos frente positivo
  - `xVelocityLimiter.calculate()`: Suaviza a entrada gradualmente
  - Multiplica por `kMaxVelocity` (3 m/s) para escalar ao intervalo correto

### Leitura da Velocidade Y (Esquerda/Direita)

```java
final var yVelocity =
    -yVelocityLimiter.calculate(MathUtil.applyDeadband(controller.getLeftX(), 0.02))
        * Drivetrain.kMaxVelocity;
```
- **Linhas 35-40**: Calcula a velocidade lateral (strafe):
  - `controller.getLeftX()`: Lê a posição horizontal do joystick esquerdo
  - Sinal negativo (`-`): Inverte porque queremos que puxar para a esquerda resulte em movimento para a esquerda
  - Mesmo processo de deadband e suavização da velocidade X

### Leitura da Velocidade de Rotação

```java
final var rot =
    -rotLimiter.calculate(MathUtil.applyDeadband(controller.getRightX(), 0.02))
        * Drivetrain.kMaxAngularVelocity;
```
- **Linhas 42-46**: Calcula a velocidade de rotação:
  - `controller.getRightX()`: Lê a posição horizontal do joystick direito
  - Sinal negativo (`-`): Inverte para que puxar para a esquerda resulte em rotação anti-horária (positiva em matemática)
  - Multiplica por `kMaxAngularVelocity` (π rad/s)

### Comando de Tração

```java
swerve.drive(xVelocity, yVelocity, rot, fieldRelative, getPeriod());
```
- **Linha 48**: Envia as velocidades calculadas para o método `drive()` da tração:
  - `getPeriod()`: Retorna o tempo desde a última chamada (usado pela tração para cálculos discretos)

---

## 📁 SwerveModule.java

Este arquivo representa um módulo swerve individual, responsável por controlar um motor de tração e um motor de rotação com seus encoders correspondentes.

### Cabeçalho e Imports

```java
package org.wpilib.examples.swervebot;

import org.wpilib.hardware.motor.PWMSparkMax;
import org.wpilib.hardware.rotation.Encoder;
import org.wpilib.math.controller.PIDController;
import org.wpilib.math.controller.ProfiledPIDController;
import org.wpilib.math.controller.SimpleMotorFeedforward;
import org.wpilib.math.geometry.Rotation2d;
import org.wpilib.math.kinematics.SwerveModulePosition;
import org.wpilib.math.kinematics.SwerveModuleVelocity;
import org.wpilib.math.trajectory.TrapezoidProfile;
```
- **Linhas 5-15**: Importações necessárias:
  - `PWMSparkMax`: Controlador de motor compatível com protocolo PWM
  - `Encoder`: Hardware para medir rotação/distância
  - `PIDController`: Controlador proporcional-integral-derivativo básico
  - `ProfiledPIDController`: PID com limites de aceleração (perfil trapezoidal)
  - `SimpleMotorFeedforward`: Feedforward para compensar inércia do motor
  - `Rotation2d`: Representa um ângulo em 2D
  - `SwerveModulePosition` / `SwerveModuleVelocity`: Estruturas de dados do módulo

### Constantes do Módulo

```java
private static final double kWheelRadius = 0.0508;
private static final int kEncoderResolution = 4096;
```
- **Linhas 17-18**: Constantes físicas:
  - `kWheelRadius`: Raio da roda em metros (0.0508 m = 2 polegadas)
  - `kEncoderResolution`: Pulsos por rotação do encoder (4096 = resolução típica)

### Constantes de Velocidade e Aceleração

```java
private static final double kModuleMaxAngularVelocity = Drivetrain.kMaxAngularVelocity;
private static final double kModuleMaxAngularAcceleration =
    2 * Math.PI; // radians per second squared
```
- **Linhas 20-22**: Limites de rotação:
  - `kModuleMaxAngularVelocity`: Velocidade máxima de rotação da roda (compartilhada com o chassi)
  - `kModuleMaxAngularAcceleration`: Aceleração máxima de rotação (2π rad/s² = uma rotação completa por segundo ao quadrado)

### Componentes de Hardware

```java
private final PWMSparkMax driveMotor;
private final PWMSparkMax turningMotor;

private final Encoder driveEncoder;
private final Encoder turningEncoder;
```
- **Linhas 24-27**: Declarações dos componentes de hardware do módulo:
  - `driveMotor`: Motor que propulsiona a roda para frente/trás
  - `turningMotor`: Motor que rotaciona o módulo para alterar direção
  - `driveEncoder`: Encoder que mede a velocidade/distância da tração
  - `turningEncoder`: Encoder que mede o ângulo de rotação do módulo

### Controladores PID

```java
private final PIDController drivePIDController = new PIDController(1, 0, 0);
```
- **Linha 30**: Cria um controlador PID para o motor de tração:
  - Parâmetros (1, 0, 0) significam:
    - kP = 1: Ganho proporcional (ajusta velocidade com base no erro)
    - kI = 0: Ganho integral (sem integração)
    - kD = 0: Ganho derivativo (sem amortecimento)
  - Comentário indica que estes são valores de exemplo e devem ser sintonizados para cada robô

### Controlador PID Perfilado para Rotação

```java
private final ProfiledPIDController turningPIDController =
    new ProfiledPIDController(
        1,
        0,
        0,
        new TrapezoidProfile.Constraints(
            kModuleMaxAngularVelocity, kModuleMaxAngularAcceleration));
```
- **Linhas 33-39**: Cria um controlador PID especial para o motor de rotação:
  - Usa um perfil trapezoidal que respeita limites de velocidade e aceleração
  - Parâmetros: kP=1, kI=0, kD=0 (mesmos como o drive, também valores de exemplo)
  - `TrapezoidProfile.Constraints`: Define velocidade e aceleração máximas

### Feedforward dos Motores

```java
private final SimpleMotorFeedforward driveFeedforward = new SimpleMotorFeedforward(1, 3);
private final SimpleMotorFeedforward turnFeedforward = new SimpleMotorFeedforward(1, 0.5);
```
- **Linhas 42-43**: Feedforward para compensar atrito e inércia:
  - `driveFeedforward`: Parâmetros (1, 3) = ganho estático e dinâmico para motor de tração
  - `turnFeedforward`: Parâmetros (1, 0.5) = ganho estático e dinâmico para motor de rotação
  - Feedforward melhora a resposta do sistema adicionando voltagem pré-calculada

### Construtor do Módulo

```java
public SwerveModule(
    int driveMotorChannel,
    int turningMotorChannel,
    int driveEncoderChannelA,
    int driveEncoderChannelB,
    int turningEncoderChannelA,
    int turningEncoderChannelB) {
```
- **Linhas 50-56**: Construtor que recebe 6 parâmetros (canais de hardware):
  - Canais para os dois motores (PWM)
  - Canais A e B para cada encoder (entrada digital DIO)

### Inicialização dos Motores

```java
driveMotor = new PWMSparkMax(driveMotorChannel);
turningMotor = new PWMSparkMax(turningMotorChannel);
```
- **Linhas 57-58**: Cria instâncias dos controladores de motor usando os canais fornecidos.

### Inicialização dos Encoders

```java
driveEncoder = new Encoder(driveEncoderChannelA, driveEncoderChannelB);
turningEncoder = new Encoder(turningEncoderChannelA, turningEncoderChannelB);
```
- **Linhas 60-61**: Cria instâncias dos encoders usando seus canais A e B.

### Configuração de Escala do Encoder de Tração

```java
driveEncoder.setDistancePerPulse(2 * Math.PI * kWheelRadius / kEncoderResolution);
```
- **Linha 66**: Define quantos metros a roda se move por pulso do encoder:
  - `2 * Math.PI * kWheelRadius`: Circunferência da roda (metro)
  - Dividido por `kEncoderResolution`: Pulsos por rotação
  - Resultado: metros por pulso
  - Agora quando o encoder retornar um valor, será em metros, não em pulsos

### Configuração de Escala do Encoder de Rotação

```java
turningEncoder.setDistancePerPulse(2 * Math.PI / kEncoderResolution);
```
- **Linha 71**: Define quantos radianos o módulo rotaciona por pulso:
  - `2 * Math.PI`: Radianos em uma rotação completa
  - Dividido por `kEncoderResolution`: Pulsos por rotação
  - Resultado: radianos por pulso
  - O encoder de rotação retornará valores em radianos

### Configuração do PID de Rotação

```java
turningPIDController.enableContinuousInput(-Math.PI, Math.PI);
```
- **Linha 75**: Configura o PID de rotação para tratamento contínuo de ângulos:
  - Entrada contínua entre -π e π radianos (-180° a 180°)
  - Permite que o PID "envolva" de 180° para -180° em vez de ir por 360°
  - Por exemplo: rotacionar de 170° para -170° é apenas 20° de diferença

### Método para Obter Posição

```java
public SwerveModulePosition getPosition() {
  return new SwerveModulePosition(
      driveEncoder.getDistance(), new Rotation2d(turningEncoder.getDistance()));
}
```
- **Linhas 82-85**: Retorna a posição atual do módulo:
  - `driveEncoder.getDistance()`: Distância que a roda viajou em metros
  - `new Rotation2d(...)`: Ângulo atual do módulo em radianos
  - Retorna uma estrutura contendo ambas as informações

### Método para Obter Velocidade

```java
public SwerveModuleVelocity getVelocity() {
  return new SwerveModuleVelocity(
      driveEncoder.getRate(), new Rotation2d(turningEncoder.getDistance()));
}
```
- **Linhas 92-95**: Retorna a velocidade atual do módulo:
  - `driveEncoder.getRate()`: Velocidade da roda em metros por segundo
  - `new Rotation2d(...)`: Ângulo atual do módulo (mantém a estrutura consistent)

### Método para Definir Velocidade Desejada

```java
public void setDesiredVelocity(SwerveModuleVelocity desiredVelocity) {
```
- **Linhas 102-103**: Método que comanda o módulo a atingir uma velocidade desejada.

### Obtenção da Rotação Atual

```java
var encoderRotation = new Rotation2d(turningEncoder.getDistance());
```
- **Linha 104**: Lê a rotação atual do encoder de rotação.

### Otimização da Velocidade

```java
SwerveModuleVelocity velocity =
    desiredVelocity.optimize(encoderRotation).cosineScale(encoderRotation);
```
- **Linhas 109-110**: Otimiza a velocidade desejada:
  - `optimize()`: Ajusta o ângulo desejado para minimizar rotação necessária
    - Se for mais fácil ir na direção oposta, inverte a direção e a velocidade
  - `cosineScale()`: Escala a velocidade pelo cosseno do erro de ângulo
    - Se o ângulo não for perfeito, reduz a velocidade proporcional ao erro
    - Resulta em movimento mais suave

### Cálculo da Saída de Tração

```java
final double driveOutput =
    drivePIDController.calculate(driveEncoder.getRate(), velocity.velocity)
        + driveFeedforward.calculate(desiredVelocity.velocity);
```
- **Linhas 114-116**: Calcula a voltagem para o motor de tração:
  - `drivePIDController.calculate()`: PID que compara velocidade real vs. desejada
  - `driveFeedforward.calculate()`: Adiciona voltagem pré-calculada para melhor resposta
  - Soma ambas as contribuições

### Cálculo da Saída de Rotação

```java
final double turnOutput =
    turningPIDController.calculate(turningEncoder.getDistance(), velocity.angle.getRadians())
        + turnFeedforward.calculate(turningPIDController.getSetpoint().velocity);
```
- **Linhas 119-121**: Calcula a voltagem para o motor de rotação:
  - `turningPIDController.calculate()`: PID que compara ângulo real vs. desejado
  - `getSetpoint().velocity`: Obtém a velocidade de rotação gerada pelo perfil trapezoidal
  - `turnFeedforward.calculate()`: Adiciona feedforward usando a velocidade calculada

### Aplicação das Voltagens

```java
driveMotor.setVoltage(driveOutput);
turningMotor.setVoltage(turnOutput);
```
- **Linhas 123-124**: Envia as voltagens calculadas aos motores:
  - `setVoltage()`: Define a voltagem que o motor deve receber (-12V a +12V típico)
  - Isso executa o movimento calculado no hardware

---

## 📊 Resumo da Arquitetura

```
Robot.java (Controle Principal)
    ↓
    Lê Joystick → Limita Taxa de Mudança → Cria Velocidades
    ↓
DriveTrain.java (Tração)
    ↓
    Converte para Relativo ao Campo (se necessário)
    ↓
    Calcula Velocidades para Cada Módulo (Cinemática)
    ↓
    Redimensiona se Ultrapassar Máximo
    ↓
SwerveModule.java (Módulos Individuais)
    ↓
    Otimiza Ângulo e Escala Velocidade
    ↓
    PID + Feedforward para Tração
    ↓
    PID + Feedforward para Rotação
    ↓
    Envia Voltagem aos Motores
```

---

## 🎯 Fluxo de Dados Exemplo

Se o joystick esquerdo for empurrado para frente em um joystick com valor -1:

1. **Robot.java**: `controller.getLeftY()` retorna -1
2. Multiplica por -1 (inverte) = 1
3. Aplica deadband, limita taxa de mudança = 1 (eventual)
4. Multiplica por `kMaxVelocity` = 3 m/s
5. **DriveTrain.java**: Recebe `xVelocity = 3 m/s`
6. Converte para velocidades de roda usando cinemática
7. Envia para cada **SwerveModule**
8. **SwerveModule**: Otimiza ângulo, calcula PID e feedforward
9. Define voltagem nos motores → Robô se move para frente!
- Cria `SimpleMotorFeedforward` para melhorar a resposta dos motores.
- No construtor, configura encoders e define distância por pulso:
  - `driveEncoder` usa a circunferência da roda dividida pela resolução.
  - `turningEncoder` usa a volta completa em radianos dividida pela resolução.
- `enableContinuousInput(-Math.PI, Math.PI)` — Faz o controle de ângulo considerar o giro contínuo, evitando saltos de -π para +π.
- `getPosition()` — Retorna a posição atual do módulo como distância e ângulo.
- `getVelocity()` — Retorna a velocidade atual do módulo.
- `setDesiredVelocity(...)` — Ajusta a velocidade desejada do módulo.
- `desiredVelocity.optimize(encoderRotation).cosineScale(encoderRotation)` — Otimiza o ângulo do módulo para girar o mínimo possível e suaviza a velocidade.
- Calcula as tensões para os motores de deslocamento e giro usando PID e feedforward.
- `setVoltage(...)` — Envia o comando final aos motores.

## Resumo

### `DriveTrain.java`
- Define as velocidades máximas e as posições dos quatro módulos swerve.
- Configura a IMU e o sistema de cinemática/odometria.
- Converte as velocidades do chassi em comandos individuais para cada roda.
- Atualiza a posição do robô no campo usando sensores e encoders.

### `Robot.java`
- Define o comportamento do robô em modo autônomo e teleoperado.
- Lê o gamepad e aplica deadband e limitadores para suavizar os comandos.
- Transforma os valores do joystick em velocidades `x`, `y` e de rotação.
- Envia os comandos para o subsistema `Drivetrain`.

### `SwerveModule.java`
- Representa cada módulo de roda com motor de deslocamento, motor de giro e encoders.
- Usa PID e feedforward para controlar velocidade e ângulo do módulo.
- Otimiza o ângulo para minimizar a rotação do módulo e suavizar o movimento.
- Aplica voltagem aos motores para executar a velocidade desejada.

## Créditos
- Código base: WPILib Examples (FIRST Robotics), "swervebot"
- Adaptação: Equipe Manna Roosters 7033
