# YoloUno-Async-IoT-Systems

A collection of MicroPython embedded programming labs built on the **Yolo Uno** microcontroller board. The scripts focus on cooperative multitasking with `asyncio`, non-blocking hardware control, and producer-consumer task synchronization using binary semaphores.

## What's Inside

Instead of relying on traditional blocking `time.sleep()` loops that freeze the microcontroller, these labs structure hardware I/O into independent asynchronous tasks:

1. **Concurrent Task Scheduling (`lab1_concurrent_tasks/`)**
   - **`independent_blinking.py`**: Runs onboard LED (`D13`) blinking and a 5-color NeoPixel sequence concurrently on separate timing intervals without interfering with each other.
   - **`traffic_light_fsm.py`**: Simulates a 3-phase traffic light controller (Red 7s $\rightarrow$ Yellow 2s $\rightarrow$ Green 5s) alongside a 1Hz system heartbeat LED.

2. **Sensor Polling & Semaphore Synchronization (`lab3_sensor_semaphore/`)**
   - **`dht20_lcd_monitor.py`**: Decouples periodic temperature/humidity polling (`DHT20`) from screen rendering (`LCD1602`) using an `asyncio.Semaphore` so the display only refreshes when new sensor readings arrive.
   - **`thermal_neopixel_indicator.py`**: Uses semaphore signaling to drive a real-time thermal threshold indicator on the NeoPixel (Blue `< 20°C`, Green `20–27.9°C`, Red `>= 28°C`).

## System Architecture (Producer-Consumer Pattern)

```text
+-----------------------+       release()       +-----------------------+
|   monitoring_task()   | --------------------> |  asyncio.Semaphore(0) |
|  (Polls DHT20 / 5s)   |                       +-----------------------+
+-----------------------+                                   |
            |                                               | acquire()
            v                                               v
  [ Shared Buffer: ]                            +-----------------------+
  [ temp_val, humi ] -------------------------> |  lcd_task() /         |
                                                |  neopixel_task()      |
                                                +-----------------------+
