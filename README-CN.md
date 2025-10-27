# nof1.ai-predictive-prompt

[English](README.md) | [中文](README-CN.md)

| 根据 https://nof1.ai/ 网站接口中返回的 [user_prompt](prompts/user_prompt_cn.md)、[cot_trace](prompts/cot_trace_cn.md)、llm_response 使用 chatgpt 来推测 [system_prompt](prompts/predictive_system_prompt_cn.md)

# 预测的 System Prompt

[system_prompt](prompts/predictive_system_prompt_cn.md)

# 获取推测 Prompt 流程

1. 请求：https://nof1.ai/api/conversations 获取到对话列表 例如：

```json
{
  "conversations": [
    {
      "id": "claude-sonnet-4-5_1761529280.571673",
      "user_prompt": "xxx",
      "llm_response": {
        "ETH": {
          "quantity": 2.45,
          "stop_loss": 3945,
          "signal": "hold",
          "profit_target": 4445,
          "invalidation_condition": "4H MACD turns negative or price closes below $3,950 on 4H timeframe",
          "justification": "",
          "confidence": 0.65,
          "leverage": 10,
          "risk_usd": 350,
          "coin": "ETH"
        }
      },
      "cycle_id": 3075,
      "inserted_at": 1761529283.999278,
      "cot_trace": "xxx",
      "model_id": "claude-sonnet-4-5",
      "skill": "swing_trading",
      "cot_trace_summary": "xxx",
      "timestamp": 1761529280.570891,
      "run_id": "20251022131211"
    }
  ]
}
```

2. 获取到 [user_prompt](prompts/user_prompt_cn.md) 和 [cot_trace](prompts/cot_trace_cn.md)
3. 查看 llm_response，查看到需要 llm 返回的是一段 json，包含币种以及各个参数
4. 接口中没有返回 system_prompt，所以需要推测出 [system_prompt](prompts/predictive_system_prompt_cn.md)，我使用 chatgpt、deepseek、qwen 分别推测了一遍，感觉 chatgpt 的还是最全面
5. 测试：将 [system_prompt](prompts/predictive_system_prompt_cn.md) 和 [user_prompt](prompts/user_prompt_cn.md) 发送给 deepseek-R1 或者其他模型，看其返回的结果是否跟接口中的结果一致
   ![对比结果](imgs/vs.png)
