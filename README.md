# Kadence-s-SnakeGame2-Java
This is my snake game that i talked with chatgpt to help me make.

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.Random;
import javax.sound.sampled.*;
import java.io.File;
import java.io.IOException;

public class SnakeGame extends JFrame {

    private CardLayout cardLayout;
    private JPanel mainPanel;
    private OpeningPanel openingPanel;
    private GamePanel gamePanel;

    public SnakeGame() {
        setTitle("Kadence's Snake Game");
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setResizable(false);

        cardLayout = new CardLayout();
        mainPanel = new JPanel(cardLayout);

        openingPanel = new OpeningPanel();
        gamePanel = new GamePanel();

        mainPanel.add(openingPanel, "Opening");
        mainPanel.add(gamePanel, "Game");

        add(mainPanel);
        pack();
        setLocationRelativeTo(null);
        setVisible(true);

        // Switch to game panel and request focus so arrow keys work
        openingPanel.startButton.addActionListener(e -> {
            cardLayout.show(mainPanel, "Game");
            gamePanel.requestFocusInWindow();
        });
    }

    public static void main(String[] args) {
        new SnakeGame();
    }

    // --- Opening Screen ---
    class OpeningPanel extends JPanel {
        JButton startButton;

        public OpeningPanel() {
            setPreferredSize(new Dimension(600, 600));
            setBackground(Color.black);
            setLayout(null);

            startButton = new JButton("Start Game");
            startButton.setBounds(240, 400, 120, 50);
            add(startButton);
        }

        @Override
        protected void paintComponent(Graphics g) {
            super.paintComponent(g);
            g.setColor(Color.green);
            g.setFont(new Font("Ink Free", Font.BOLD, 35));
            FontMetrics metrics = getFontMetrics(g.getFont());
            g.drawString("Welcome To Kadence's Snake Game", 
                         (600 - metrics.stringWidth("Welcome To Kadence's Snake Game")) / 2, 300);
        }
    }
}

// --- Game Panel ---
class GamePanel extends JPanel implements ActionListener {

    private static final int WIDTH = 600;
    private static final int HEIGHT = 600;
    private static final int UNIT_SIZE = 50;
    private static final int GAME_UNITS = (WIDTH * HEIGHT) / (UNIT_SIZE * UNIT_SIZE);
    private static final int START_DELAY = 150; // slow start
    private int currentDelay = START_DELAY;

    private final int x[] = new int[GAME_UNITS];
    private final int y[] = new int[GAME_UNITS];
    private int bodyParts = 6;
    private int applesEaten;
    private int appleX;
    private int appleY;
    private char direction = 'R';
    private boolean running = false;
    private boolean gameStarted = false; // snake waits for first key press
    private Timer timer;
    private Random random;
    private JButton retryButton;

    public GamePanel() {
        random = new Random();
        setPreferredSize(new Dimension(WIDTH, HEIGHT));
        setBackground(Color.black);
        setFocusable(true);
        requestFocusInWindow();
        addKeyListener(new MyKeyAdapter());
        startGame();
    }

    public void startGame() {
        newApple();
        running = true;
        currentDelay = START_DELAY;
        gameStarted = false; // wait for key press
    }

    public void gameOver() {
        running = false;
        if (timer != null) timer.stop();
        retryButton = new JButton("Retry");
        retryButton.setBounds(WIDTH / 2 - 50, HEIGHT / 2 + 50, 100, 50);
        retryButton.addActionListener(e -> restartGame());
        setLayout(null);
        add(retryButton);
        repaint();
    }

    public void restartGame() {
        remove(retryButton);
        direction = 'R';
        bodyParts = 6;
        applesEaten = 0;
        gameStarted = false;
        for (int i = 0; i < x.length; i++) {
            x[i] = 0;
            y[i] = 0;
        }
        startGame();
        requestFocusInWindow(); // regain focus for key input
        repaint();
    }

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        draw(g);
    }

    public void draw(Graphics g) {
        if (running) {
            // Draw apple
            g.setColor(Color.red);
            g.fillOval(appleX, appleY, UNIT_SIZE, UNIT_SIZE);

            // Draw snake
            for (int i = 0; i < bodyParts; i++) {
                if (i == 0) {
                    g.setColor(Color.green); // head
                } else {
                    g.setColor(new Color(0, 100 + i * 5, 0)); // body gradient
                }
                g.fillRoundRect(x[i], y[i], UNIT_SIZE, UNIT_SIZE, 10, 10);

                // Eyes on head
                if (i == 0) {
                    g.setColor(Color.white);
                    g.fillOval(x[i] + UNIT_SIZE / 4, y[i] + UNIT_SIZE / 4, UNIT_SIZE / 5, UNIT_SIZE / 5);
                    g.fillOval(x[i] + UNIT_SIZE * 2 / 4, y[i] + UNIT_SIZE / 4, UNIT_SIZE / 5, UNIT_SIZE / 5);
                }
            }

            // Draw score
            g.setColor(Color.white);
            g.setFont(new Font("Ink Free", Font.BOLD, 25));
            FontMetrics metrics = getFontMetrics(g.getFont());
            g.drawString("Score: " + applesEaten, (WIDTH - metrics.stringWidth("Score: " + applesEaten)) / 2, g.getFont().getSize());

            // Prompt to start
            if (!gameStarted) {
                g.setFont(new Font("Ink Free", Font.BOLD, 20));
                g.setColor(Color.yellow);
                FontMetrics startMetrics = getFontMetrics(g.getFont());
                g.drawString("Press an arrow key to start", (WIDTH - startMetrics.stringWidth("Press an arrow key to start")) / 2, HEIGHT / 2);
            }

        } else {
            gameOverScreen(g);
        }
    }

    public void newApple() {
        appleX = random.nextInt(WIDTH / UNIT_SIZE) * UNIT_SIZE;
        appleY = random.nextInt(HEIGHT / UNIT_SIZE) * UNIT_SIZE;
    }

    public void move() {
        for (int i = bodyParts; i > 0; i--) {
            x[i] = x[i - 1];
            y[i] = y[i - 1];
        }

        switch (direction) {
            case 'U' -> y[0] -= UNIT_SIZE;
            case 'D' -> y[0] += UNIT_SIZE;
            case 'L' -> x[0] -= UNIT_SIZE;
            case 'R' -> x[0] += UNIT_SIZE;
        }
    }

    public void checkApple() {
        if ((x[0] == appleX) && (y[0] == appleY)) {
            bodyParts++;
            applesEaten++;
            playSound("eat.wav");
            newApple();
            increaseSpeed();
        }
    }

    private void increaseSpeed() {
        currentDelay = Math.max(30, START_DELAY - applesEaten * 5);
        if (timer != null) timer.setDelay(currentDelay);
    }

    public void checkCollisions() {
        for (int i = bodyParts; i > 0; i--) {
            if ((x[0] == x[i]) && (y[0] == y[i])) {
                gameOver();
            }
        }

        if (x[0] < 0 || x[0] >= WIDTH || y[0] < 0 || y[0] >= HEIGHT) {
            gameOver();
        }
    }

    public void gameOverScreen(Graphics g) {
        g.setColor(Color.red);
        g.setFont(new Font("Ink Free", Font.BOLD, 75));
        FontMetrics metrics1 = getFontMetrics(g.getFont());
        g.drawString("Game Over", (WIDTH - metrics1.stringWidth("Game Over")) / 2, HEIGHT / 2 - 50);

        g.setColor(Color.white);
        g.setFont(new Font("Ink Free", Font.BOLD, 30));
        FontMetrics metrics2 = getFontMetrics(g.getFont());
        g.drawString("Score: " + applesEaten, (WIDTH - metrics2.stringWidth("Score: " + applesEaten)) / 2, HEIGHT / 2);
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        if (running && gameStarted) {
            move();
            checkApple();
            checkCollisions();
        }
        repaint();
    }

    private void playSound(String soundFile) {
        try {
            File file = new File(soundFile);
            AudioInputStream audioStream = AudioSystem.getAudioInputStream(file);
            Clip clip = AudioSystem.getClip();
            clip.open(audioStream);
            clip.start();
        } catch (UnsupportedAudioFileException | IOException | LineUnavailableException e) {
            e.printStackTrace();
        }
    }

    public class MyKeyAdapter extends KeyAdapter {
        @Override
        public void keyPressed(KeyEvent e) {
            if (!running) return;

            switch (e.getKeyCode()) {
                case KeyEvent.VK_LEFT -> { if (direction != 'R') direction = 'L'; }
                case KeyEvent.VK_RIGHT -> { if (direction != 'L') direction = 'R'; }
                case KeyEvent.VK_UP -> { if (direction != 'D') direction = 'U'; }
                case KeyEvent.VK_DOWN -> { if (direction != 'U') direction = 'D'; }
            }

            if (!gameStarted) {
                timer = new Timer(currentDelay, GamePanel.this);
                timer.start();
                gameStarted = true;
            }
        }
    }
}

