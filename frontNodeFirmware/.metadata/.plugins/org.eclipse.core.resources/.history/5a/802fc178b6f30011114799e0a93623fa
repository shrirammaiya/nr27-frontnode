/* USER CODE BEGIN Header */
/**
  ******************************************************************************
  * @file           : main.c
  * @brief          : Main program body
  ******************************************************************************
  * @attention
  *
  * Copyright (c) 2026 STMicroelectronics.
  * All rights reserved.
  *
  * This software is licensed under terms that can be found in the LICENSE file
  * in the root directory of this software component.
  * If no LICENSE file comes with this software, it is provided AS-IS.
  *
  *
  *This file is written by yo boi shriram from enf batch of 29
  *yall can contact me on insta @shrirammaiya
  ******************************************************************************
  */
/* USER CODE END Header */
/* Includes ------------------------------------------------------------------*/
#include "main.h"

/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */
#include <stdint.h>
#include <stdlib.h>
/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

typedef enum {
	STATE_IDLE_SAFE = 0,
	STATE_WAIT_R2D,
	STATE_R2D_SOUND,
	STATE_DRIVING
} VehicleState_t;

typedef struct {

	//direct inputs
	uint8_t sdc_closed;
	uint8_t ts_active;
	uint8_t precharge_complete;
	uint8_t r2d_btn_pressed;

	uint16_t apps1_raw;
	uint16_t apps2_raw;
	uint16_t brake_raw;


	//flags
	uint8_t brake_pressed;
} VehicleInputs_t;


/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */

/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */
#define MAX_THROTTLE 4095
#define THROTTLE_DEADZONE 60 		//**TBD
#define MAX_RAMP 200

#define BRAKE_R2D_THRESHOLD 500 	//**TBD
#define R2D_SOUND_DURATION 2000
/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/
ADC_HandleTypeDef hadc1;
DMA_HandleTypeDef hdma_adc1;

DAC_HandleTypeDef hdac1;

I2C_HandleTypeDef hi2c1;
I2C_HandleTypeDef hi2c2;

TIM_HandleTypeDef htim2;
TIM_HandleTypeDef htim6;

/* USER CODE BEGIN PV */
volatile uint16_t adc_dma_buf[3] = {0};
volatile uint8_t control_tick_10ms = 0;
VehicleState_t current_state = STATE_IDLE_SAFE;
static uint16_t current_throttle_out = 0;
//static uint8_t pwm = 0;

volatile HAL_StatusTypeDef i2c_status1, i2c_status2;



/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_DMA_Init(void);
static void MX_ADC1_Init(void);
static void MX_I2C1_Init(void);
static void MX_TIM6_Init(void);
static void MX_TIM2_Init(void);
static void MX_I2C2_Init(void);
static void MX_DAC1_Init(void);
/* USER CODE BEGIN PFP */

void Read_All_Inputs(VehicleInputs_t *sys);
uint16_t Compute_Throttle(const VehicleInputs_t *sys);
void Reset_Throttle_Ramp(void);
void Set_Buzzer(uint8_t state);
void DAC_Send_I2C(uint16_t val_12bit);
void Set_Relay(uint8_t relay_state);
void DAC_Send_Brake(uint32_t brake_val);
/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/
/* USER CODE BEGIN 0 */

/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{

  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/

  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* Configure the system clock */
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_DMA_Init();
  MX_ADC1_Init();
  MX_I2C1_Init();
  MX_TIM6_Init();
  MX_TIM2_Init();
  MX_I2C2_Init();
  MX_DAC1_Init();
  /* USER CODE BEGIN 2 */
  HAL_ADCEx_Calibration_Start(&hadc1, ADC_SINGLE_ENDED);
  HAL_ADC_Start_DMA(&hadc1, (uint32_t*)adc_dma_buf, 3);
  HAL_DAC_Start(&hdac1, DAC_CHANNEL_1);


  Set_Buzzer(0);
  DAC_Send_I2C(0);
  Set_Relay(0);
  DAC_Send_Brake(0);

  VehicleInputs_t sys = {0};
  uint32_t r2d_start_tick = 0;
  uint8_t  buzzer_cmd = 0;
  uint8_t  relay_state = 0;
  uint16_t throttle_cmd = 0;
  uint32_t ticky = 0;

//  HAL_Delay(500);

//  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_7, GPIO_PIN_SET);

//  HAL_Delay(200);


  HAL_TIM_Base_Start_IT(&htim6);

  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {

	  if (control_tick_10ms) {


		  control_tick_10ms = 0;

		  //sample all inputs which will be used in this cycle, like posedge of clk
		  Read_All_Inputs(&sys);

		  //check if shutdown circuit is opened or TS is off (has to happen first)
		  if( (!sys.sdc_closed || !sys.ts_active) ){
			  current_state = STATE_IDLE_SAFE;
			  Reset_Throttle_Ramp();
		  }

		  switch (current_state){

		  	  // idle state -
		  	  case STATE_IDLE_SAFE:
		  		  buzzer_cmd = 0;
		  		  throttle_cmd = 0;
		  		  relay_state = 0;
//		  		  ticky = HAL_GetTick();
				  if(HAL_GetTick()-ticky >= 2000){

		  		  HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_3);
				  ticky = HAL_GetTick();

				  }

		  		  // IF sdc is closed AND TS is active, go to state where i check brake and button
		  		  if(sys.sdc_closed && sys.ts_active && sys.precharge_complete){
		  			  current_state = STATE_WAIT_R2D;

		  		  }
		  		  break;


		  	  case STATE_WAIT_R2D:
		  		  buzzer_cmd = 0;
		  		  throttle_cmd = 0;
		  		  relay_state = 0;

				  if(HAL_GetTick()-ticky >= 1000){

		  		  HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_3);
				  ticky = HAL_GetTick();
				  }


		  		  //IF brake is pressed more than threshold AND button is pressed, go to r2d sound
		  		  if(sys.r2d_btn_pressed){
		  			  r2d_start_tick = HAL_GetTick();
		  			  current_state = STATE_R2D_SOUND;
		  		  }
		  		  break;

		  	  case STATE_R2D_SOUND:
		  		  relay_state = 1;
		  		  buzzer_cmd = 1;
		  		  throttle_cmd = 0;

				  if(HAL_GetTick()-ticky >= 500){

		  		  HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_3);
				  ticky = HAL_GetTick();
				  }

		  		  // keep buzzing for 2sec
		  		  if((HAL_GetTick() - r2d_start_tick) >= R2D_SOUND_DURATION){
		  			  buzzer_cmd = 0;
		  			  current_state = STATE_DRIVING;

					  if(HAL_GetTick()-ticky >= 250){

			  		  HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_3);
					  ticky = HAL_GetTick();
					  }
		  		  }
		  		  break;

		  	  case STATE_DRIVING:
		  		  relay_state = 1;
		  		  buzzer_cmd = 0;

		  		  throttle_cmd = Compute_Throttle(&sys);

		  		  if(HAL_GetTick()-ticky >= 100)
		  		  {
					  HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_3);
					  ticky = HAL_GetTick();
		  		  }

		  		  break;

		  	  default:
		  		  current_state = STATE_IDLE_SAFE;
		  		  buzzer_cmd = 0;
		  		  throttle_cmd = 0;
		  		  Reset_Throttle_Ramp();
		  		  break;

		  }




	  }

	  	  Set_Relay(relay_state);
	  	  Set_Buzzer(buzzer_cmd);
		  DAC_Send_I2C(throttle_cmd);
		  DAC_Send_Brake(sys.brake_raw);

    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
}

/**
  * @brief System Clock Configuration
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /** Configure the main internal regulator output voltage
  */
  if (HAL_PWREx_ControlVoltageScaling(PWR_REGULATOR_VOLTAGE_SCALE1) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the RCC Oscillators according to the specified parameters
  * in the RCC_OscInitTypeDef structure.
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
  RCC_OscInitStruct.HSEState = RCC_HSE_ON;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSE;
  RCC_OscInitStruct.PLL.PLLM = 1;
  RCC_OscInitStruct.PLL.PLLN = 20;
  RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV7;
  RCC_OscInitStruct.PLL.PLLQ = RCC_PLLQ_DIV2;
  RCC_OscInitStruct.PLL.PLLR = RCC_PLLR_DIV2;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the CPU, AHB and APB buses clocks
  */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_4) != HAL_OK)
  {
    Error_Handler();
  }
}

/**
  * @brief ADC1 Initialization Function
  * @param None
  * @retval None
  */
static void MX_ADC1_Init(void)
{

  /* USER CODE BEGIN ADC1_Init 0 */

  /* USER CODE END ADC1_Init 0 */

  ADC_ChannelConfTypeDef sConfig = {0};

  /* USER CODE BEGIN ADC1_Init 1 */

  /* USER CODE END ADC1_Init 1 */

  /** Common config
  */
  hadc1.Instance = ADC1;
  hadc1.Init.ClockPrescaler = ADC_CLOCK_ASYNC_DIV256;
  hadc1.Init.Resolution = ADC_RESOLUTION_12B;
  hadc1.Init.DataAlign = ADC_DATAALIGN_RIGHT;
  hadc1.Init.ScanConvMode = ADC_SCAN_DISABLE;
  hadc1.Init.EOCSelection = ADC_EOC_SINGLE_CONV;
  hadc1.Init.LowPowerAutoWait = DISABLE;
  hadc1.Init.ContinuousConvMode = ENABLE;
  hadc1.Init.NbrOfConversion = 1;
  hadc1.Init.DiscontinuousConvMode = DISABLE;
  hadc1.Init.ExternalTrigConv = ADC_SOFTWARE_START;
  hadc1.Init.ExternalTrigConvEdge = ADC_EXTERNALTRIGCONVEDGE_NONE;
  hadc1.Init.DMAContinuousRequests = ENABLE;
  hadc1.Init.Overrun = ADC_OVR_DATA_OVERWRITTEN;
  hadc1.Init.OversamplingMode = DISABLE;
  if (HAL_ADC_Init(&hadc1) != HAL_OK)
  {
    Error_Handler();
  }

  /** Configure Regular Channel
  */
  sConfig.Channel = ADC_CHANNEL_1;
  sConfig.Rank = ADC_REGULAR_RANK_1;
  sConfig.SamplingTime = ADC_SAMPLETIME_92CYCLES_5;
  sConfig.SingleDiff = ADC_SINGLE_ENDED;
  sConfig.OffsetNumber = ADC_OFFSET_NONE;
  sConfig.Offset = 0;
  if (HAL_ADC_ConfigChannel(&hadc1, &sConfig) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN ADC1_Init 2 */

  /* USER CODE END ADC1_Init 2 */

}

/**
  * @brief DAC1 Initialization Function
  * @param None
  * @retval None
  */
static void MX_DAC1_Init(void)
{

  /* USER CODE BEGIN DAC1_Init 0 */

  /* USER CODE END DAC1_Init 0 */

  DAC_ChannelConfTypeDef sConfig = {0};

  /* USER CODE BEGIN DAC1_Init 1 */

  /* USER CODE END DAC1_Init 1 */

  /** DAC Initialization
  */
  hdac1.Instance = DAC1;
  if (HAL_DAC_Init(&hdac1) != HAL_OK)
  {
    Error_Handler();
  }

  /** DAC channel OUT1 config
  */
  sConfig.DAC_SampleAndHold = DAC_SAMPLEANDHOLD_DISABLE;
  sConfig.DAC_Trigger = DAC_TRIGGER_NONE;
  sConfig.DAC_OutputBuffer = DAC_OUTPUTBUFFER_DISABLE;
  sConfig.DAC_ConnectOnChipPeripheral = DAC_CHIPCONNECT_DISABLE;
  sConfig.DAC_UserTrimming = DAC_TRIMMING_FACTORY;
  if (HAL_DAC_ConfigChannel(&hdac1, &sConfig, DAC_CHANNEL_1) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN DAC1_Init 2 */

  /* USER CODE END DAC1_Init 2 */

}

/**
  * @brief I2C1 Initialization Function
  * @param None
  * @retval None
  */
static void MX_I2C1_Init(void)
{

  /* USER CODE BEGIN I2C1_Init 0 */

  /* USER CODE END I2C1_Init 0 */

  /* USER CODE BEGIN I2C1_Init 1 */

  /* USER CODE END I2C1_Init 1 */
  hi2c1.Instance = I2C1;
  hi2c1.Init.Timing = 0x10D19CE4;
  hi2c1.Init.OwnAddress1 = 0;
  hi2c1.Init.AddressingMode = I2C_ADDRESSINGMODE_7BIT;
  hi2c1.Init.DualAddressMode = I2C_DUALADDRESS_DISABLE;
  hi2c1.Init.OwnAddress2 = 0;
  hi2c1.Init.OwnAddress2Masks = I2C_OA2_NOMASK;
  hi2c1.Init.GeneralCallMode = I2C_GENERALCALL_DISABLE;
  hi2c1.Init.NoStretchMode = I2C_NOSTRETCH_DISABLE;
  if (HAL_I2C_Init(&hi2c1) != HAL_OK)
  {
    Error_Handler();
  }

  /** Configure Analogue filter
  */
  if (HAL_I2CEx_ConfigAnalogFilter(&hi2c1, I2C_ANALOGFILTER_ENABLE) != HAL_OK)
  {
    Error_Handler();
  }

  /** Configure Digital filter
  */
  if (HAL_I2CEx_ConfigDigitalFilter(&hi2c1, 0) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN I2C1_Init 2 */

  /* USER CODE END I2C1_Init 2 */

}

/**
  * @brief I2C2 Initialization Function
  * @param None
  * @retval None
  */
static void MX_I2C2_Init(void)
{

  /* USER CODE BEGIN I2C2_Init 0 */

  /* USER CODE END I2C2_Init 0 */

  /* USER CODE BEGIN I2C2_Init 1 */

  /* USER CODE END I2C2_Init 1 */
  hi2c2.Instance = I2C2;
  hi2c2.Init.Timing = 0x10D19CE4;
  hi2c2.Init.OwnAddress1 = 0;
  hi2c2.Init.AddressingMode = I2C_ADDRESSINGMODE_7BIT;
  hi2c2.Init.DualAddressMode = I2C_DUALADDRESS_DISABLE;
  hi2c2.Init.OwnAddress2 = 0;
  hi2c2.Init.OwnAddress2Masks = I2C_OA2_NOMASK;
  hi2c2.Init.GeneralCallMode = I2C_GENERALCALL_DISABLE;
  hi2c2.Init.NoStretchMode = I2C_NOSTRETCH_DISABLE;
  if (HAL_I2C_Init(&hi2c2) != HAL_OK)
  {
    Error_Handler();
  }

  /** Configure Analogue filter
  */
  if (HAL_I2CEx_ConfigAnalogFilter(&hi2c2, I2C_ANALOGFILTER_ENABLE) != HAL_OK)
  {
    Error_Handler();
  }

  /** Configure Digital filter
  */
  if (HAL_I2CEx_ConfigDigitalFilter(&hi2c2, 0) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN I2C2_Init 2 */

  /* USER CODE END I2C2_Init 2 */

}

/**
  * @brief TIM2 Initialization Function
  * @param None
  * @retval None
  */
static void MX_TIM2_Init(void)
{

  /* USER CODE BEGIN TIM2_Init 0 */

  /* USER CODE END TIM2_Init 0 */

  TIM_ClockConfigTypeDef sClockSourceConfig = {0};
  TIM_MasterConfigTypeDef sMasterConfig = {0};
  TIM_OC_InitTypeDef sConfigOC = {0};

  /* USER CODE BEGIN TIM2_Init 1 */

  /* USER CODE END TIM2_Init 1 */
  htim2.Instance = TIM2;
  htim2.Init.Prescaler = 79;
  htim2.Init.CounterMode = TIM_COUNTERMODE_UP;
  htim2.Init.Period = 499;
  htim2.Init.ClockDivision = TIM_CLOCKDIVISION_DIV1;
  htim2.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_DISABLE;
  if (HAL_TIM_Base_Init(&htim2) != HAL_OK)
  {
    Error_Handler();
  }
  sClockSourceConfig.ClockSource = TIM_CLOCKSOURCE_INTERNAL;
  if (HAL_TIM_ConfigClockSource(&htim2, &sClockSourceConfig) != HAL_OK)
  {
    Error_Handler();
  }
  if (HAL_TIM_PWM_Init(&htim2) != HAL_OK)
  {
    Error_Handler();
  }
  sMasterConfig.MasterOutputTrigger = TIM_TRGO_RESET;
  sMasterConfig.MasterSlaveMode = TIM_MASTERSLAVEMODE_DISABLE;
  if (HAL_TIMEx_MasterConfigSynchronization(&htim2, &sMasterConfig) != HAL_OK)
  {
    Error_Handler();
  }
  sConfigOC.OCMode = TIM_OCMODE_PWM1;
  sConfigOC.Pulse = 250;
  sConfigOC.OCPolarity = TIM_OCPOLARITY_HIGH;
  sConfigOC.OCFastMode = TIM_OCFAST_DISABLE;
  if (HAL_TIM_PWM_ConfigChannel(&htim2, &sConfigOC, TIM_CHANNEL_1) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN TIM2_Init 2 */

  /* USER CODE END TIM2_Init 2 */
  HAL_TIM_MspPostInit(&htim2);

}

/**
  * @brief TIM6 Initialization Function
  * @param None
  * @retval None
  */
static void MX_TIM6_Init(void)
{

  /* USER CODE BEGIN TIM6_Init 0 */

  /* USER CODE END TIM6_Init 0 */

  TIM_MasterConfigTypeDef sMasterConfig = {0};

  /* USER CODE BEGIN TIM6_Init 1 */

  /* USER CODE END TIM6_Init 1 */
  htim6.Instance = TIM6;
  htim6.Init.Prescaler = 7999;
  htim6.Init.CounterMode = TIM_COUNTERMODE_UP;
  htim6.Init.Period = 99;
  htim6.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_ENABLE;
  if (HAL_TIM_Base_Init(&htim6) != HAL_OK)
  {
    Error_Handler();
  }
  sMasterConfig.MasterOutputTrigger = TIM_TRGO_RESET;
  sMasterConfig.MasterSlaveMode = TIM_MASTERSLAVEMODE_DISABLE;
  if (HAL_TIMEx_MasterConfigSynchronization(&htim6, &sMasterConfig) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN TIM6_Init 2 */

  /* USER CODE END TIM6_Init 2 */

}

/**
  * Enable DMA controller clock
  */
static void MX_DMA_Init(void)
{

  /* DMA controller clock enable */
  __HAL_RCC_DMA1_CLK_ENABLE();

  /* DMA interrupt init */
  /* DMA1_Channel1_IRQn interrupt configuration */
  HAL_NVIC_SetPriority(DMA1_Channel1_IRQn, 1, 0);
  HAL_NVIC_EnableIRQ(DMA1_Channel1_IRQn);

}

/**
  * @brief GPIO Initialization Function
  * @param None
  * @retval None
  */
static void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};
  /* USER CODE BEGIN MX_GPIO_Init_1 */

  /* USER CODE END MX_GPIO_Init_1 */

  /* GPIO Ports Clock Enable */
  __HAL_RCC_GPIOH_CLK_ENABLE();
  __HAL_RCC_GPIOC_CLK_ENABLE();
  __HAL_RCC_GPIOA_CLK_ENABLE();
  __HAL_RCC_GPIOB_CLK_ENABLE();

  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(GPIOC, LED8_Pin|G_OC6_RTDS_Pin|G_OC7_SHT_Pin, GPIO_PIN_RESET);

  /*Configure GPIO pins : LED8_Pin G_OC6_RTDS_Pin G_OC7_SHT_Pin */
  GPIO_InitStruct.Pin = LED8_Pin|G_OC6_RTDS_Pin|G_OC7_SHT_Pin;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);

  /*Configure GPIO pins : TSMS_S_Pin SHTD_S_Pin */
  GPIO_InitStruct.Pin = TSMS_S_Pin|SHTD_S_Pin;
  GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

  /*Configure GPIO pins : G_IB12_Pin G_IB14_Pin */
  GPIO_InitStruct.Pin = G_IB12_Pin|G_IB14_Pin;
  GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  HAL_GPIO_Init(GPIOB, &GPIO_InitStruct);

  /* USER CODE BEGIN MX_GPIO_Init_2 */

  /* USER CODE END MX_GPIO_Init_2 */
}

/* USER CODE BEGIN 4 */

void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim) {
    if (htim->Instance == TIM6) {
        control_tick_10ms = 1;
    }
}



void Read_All_Inputs(VehicleInputs_t *sys) {

	// read all the inputs
    sys->sdc_closed        = (HAL_GPIO_ReadPin(SHTD_S_GPIO_Port, SHTD_S_Pin) == GPIO_PIN_SET);
    sys->ts_active         = (HAL_GPIO_ReadPin(TSMS_S_GPIO_Port, TSMS_S_Pin) == GPIO_PIN_SET);
    sys->precharge_complete = (HAL_GPIO_ReadPin(G_IB14_GPIO_Port, G_IB14_Pin) == GPIO_PIN_SET);
    sys->r2d_btn_pressed = (HAL_GPIO_ReadPin(G_IB12_GPIO_Port, G_IB12_Pin) == GPIO_PIN_SET);



    sys->apps1_raw = adc_dma_buf[0];
    sys->apps2_raw = adc_dma_buf[1];
    sys->brake_raw = adc_dma_buf[2];


    sys->brake_pressed = (sys->brake_raw > BRAKE_R2D_THRESHOLD);
}


uint16_t Compute_Throttle(const VehicleInputs_t *sys) {
    // 1. APPS Plausibility & Fault Checks (Run BEFORE ramping!)
    //    - Check out-of-range (open/short circuit < min or > max)
    //    - Check APPS1 vs APPS2 agreement (>10% deviation -> fault)
    //    - Check BSPD / Brake + Throttle overlap (>25% throttle while braking)
    //    - If ANY fault is active: Reset_Throttle_Ramp(); return 0;


	//APPS Plausibility check
//	if( abs(sys->apps1_raw - sys->apps2_raw) > MAX_THROTTLE / 10){
//		Reset_Throttle_Ramp();
//		return 0;
//	}

//	else{




//		uint16_t target = (sys->apps1_raw + sys->apps2_raw)/2;
	uint16_t target = (sys->apps1_raw);


    //deadzone and cap
    if (target < THROTTLE_DEADZONE) {
        target = 0;
    }

    else if (target> MAX_THROTTLE) {
            target = MAX_THROTTLE;
        }


    //slow ramp up

    if (target <= current_throttle_out) {
		// decreasing throttle means instantaneous drop
		current_throttle_out = target;
        }

    else {

            uint16_t delta = target - current_throttle_out;
            current_throttle_out += (delta > MAX_RAMP) ? MAX_RAMP: delta;
        }

        return current_throttle_out;
	}

//}

void Reset_Throttle_Ramp(void) {
    current_throttle_out = 0;
}


void Set_Buzzer(uint8_t state){


	static uint8_t is_buzzing = 0;

	if(state && !is_buzzing) HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1);
	else if (!state && is_buzzing) HAL_TIM_PWM_Stop(&htim2, TIM_CHANNEL_1);


	HAL_GPIO_WritePin(G_OC6_RTDS_GPIO_Port, G_OC6_RTDS_Pin, state ? GPIO_PIN_SET:GPIO_PIN_RESET);


}


void DAC_Send_I2C(uint16_t val_12bit) {
    if (val_12bit > MAX_THROTTLE) {
        val_12bit = MAX_THROTTLE;
    }

    //both output identical for now


    uint8_t i2c_buf[2];
    i2c_buf[0] = (val_12bit >> 8) & 0x0F;
    i2c_buf[1] = val_12bit & 0xFF;



    i2c_status1 = HAL_I2C_Master_Transmit(&hi2c1, 0x60<<1, i2c_buf, 2, 5); //out1
    i2c_status2 = HAL_I2C_Master_Transmit(&hi2c1, 0x65<<1, i2c_buf, 2, 5); //out2

}


void Set_Relay(uint8_t state){
	HAL_GPIO_WritePin(G_OC7_SHT_GPIO_Port, G_OC7_SHT_Pin, state);
}

void DAC_Send_Brake(uint32_t brake_val){

	uint32_t final_brake_val;

	if(brake_val < 10) final_brake_val = 0;
	else if(brake_val > 4095) final_brake_val = 4096;
	else final_brake_val = brake_val;

	HAL_DAC_SetValue(&hdac1, DAC1_CHANNEL_1, DAC_ALIGN_12B_R, final_brake_val);

}

/* USER CODE END 4 */

/**
  * @brief  This function is executed in case of error occurrence.
  * @retval None
  */
void Error_Handler(void)
{
  /* USER CODE BEGIN Error_Handler_Debug */
  /* User can add his own implementation to report the HAL error return state */
  __disable_irq();
  while (1)
  {
  }
  /* USER CODE END Error_Handler_Debug */
}
#ifdef USE_FULL_ASSERT
/**
  * @brief  Reports the name of the source file and the source line number
  *         where the assert_param error has occurred.
  * @param  file: pointer to the source file name
  * @param  line: assert_param error line source number
  * @retval None
  */
void assert_failed(uint8_t *file, uint32_t line)
{
  /* USER CODE BEGIN 6 */
  /* User can add his own implementation to report the file name and line number,
     ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
  /* USER CODE END 6 */
}
#endif /* USE_FULL_ASSERT */
