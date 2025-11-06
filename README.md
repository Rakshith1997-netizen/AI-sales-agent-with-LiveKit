# AI Sales Agent with LiveKit and Cerebras

An intelligent voice-based sales agent built with LiveKit Agents SDK and powered by Cerebras's ultra-fast inference engine. This project demonstrates real-time conversational AI capabilities for sales interactions with extremely low latency.

## Overview

This AI sales agent can engage in natural conversations with potential customers, answer questions about products, and guide them through the sales process. It leverages:

- **LiveKit**: Real-time WebRTC infrastructure for voice interactions
- **Cerebras**: Ultra-fast LLM inference for near-instant responses
- **Cartesia**: High-quality text-to-speech synthesis
- **Silero VAD**: Voice activity detection for natural conversation flow

## Features

- 🎤 **Real-time Voice Interaction**: Seamless bidirectional voice communication
- ⚡ **Ultra-low Latency**: Powered by Cerebras for instant response generation
- 🤖 **Context-Aware Conversations**: Maintains conversation context for natural interactions
- 🎯 **Sales-Focused**: Optimized for product inquiries and sales discussions
- 🔊 **Natural Speech**: High-quality TTS with Cartesia
- 🎛️ **Interactive UI**: Built-in controls for managing the conversation

## Prerequisites

Before running this project, ensure you have:

- Python 3.12 or higher
- LiveKit account and credentials
- Cerebras API key
- Cartesia API key (for TTS)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd AI-sales-agent-with-LiveKit
```

2. Install dependencies:
```bash
pip install livekit-agents livekit-plugins-openai livekit-plugins-silero livekit-plugins-cartesia
```

3. Set up environment variables:
```bash
export LIVEKIT_URL=<your-livekit-url>
export LIVEKIT_API_KEY=<your-api-key>
export LIVEKIT_API_SECRET=<your-api-secret>
export CEREBRAS_API_KEY=<your-cerebras-key>
export CARTESIA_API_KEY=<your-cartesia-key>
```

## Usage

### Running the Agent

The project is set up as a Jupyter notebook for easy experimentation:

1. Open the notebook:
```bash
jupyter notebook voiceagent.ipynb
```

2. Run all cells to start the agent

3. The agent will launch with a web interface where you can:
   - Connect to the voice session
   - Monitor conversation state
   - View real-time transcripts
   - Control audio settings

### Customizing the Agent

You can customize the agent's behavior by modifying the context in the notebook:

- **Product Information**: Update the context with your specific product details
- **Personality**: Adjust the agent's tone and communication style
- **Sales Strategy**: Configure how the agent approaches different types of inquiries

## Architecture

```
User (Browser) <-> LiveKit Room <-> AI Agent
                                      ├── STT (Cartesia)
                                      ├── LLM (Cerebras)
                                      └── TTS (Cartesia)
```

### Components

1. **Voice Input Processing**:
   - Silero VAD for voice activity detection
   - Cartesia STT for speech-to-text conversion

2. **Intelligence Layer**:
   - Cerebras LLM for ultra-fast response generation
   - Context management for conversation continuity

3. **Voice Output**:
   - Cartesia TTS for natural speech synthesis
   - Real-time audio streaming via LiveKit

## Configuration

Key configuration options in the notebook:

- **Room Settings**: Configure LiveKit room parameters
- **Context**: Define the agent's knowledge base and personality
- **Audio Settings**: Adjust voice parameters and quality
- **Response Settings**: Tune LLM parameters for desired behavior

## Troubleshooting

### Connection Issues

If you encounter connection errors:
- Verify your LiveKit credentials are correct
- Ensure your LiveKit server is accessible
- Check firewall settings for WebRTC traffic

### STT/TTS Errors

If Cartesia STT/TTS fails:
- Verify your Cartesia API key is valid
- Check your API rate limits
- Ensure stable internet connection

### Slow Responses

If responses are delayed:
- Verify Cerebras API key is configured
- Check network latency to Cerebras endpoints
- Review context length (shorter contexts = faster responses)

## Performance

This setup leverages Cerebras's inference engine, which provides:
- **Response Times**: Typically under 100ms for LLM inference
- **Throughput**: Handles multiple concurrent conversations
- **Scalability**: Easily scales with LiveKit's infrastructure

## Use Cases

- **E-commerce**: Answer product questions and guide purchases
- **Lead Qualification**: Engage and qualify potential customers
- **Customer Support**: Provide initial support and route complex queries
- **Appointment Scheduling**: Collect information and schedule meetings
- **Product Demos**: Walk customers through product features

## Development

### Project Structure

```
AI-sales-agent-with-LiveKit/
├── voiceagent.ipynb    # Main notebook with agent implementation
└── README.md           # This file
```

### Extending the Agent

To add new capabilities:

1. **Add Custom Tools**: Implement function calling for specific actions
2. **Integrate Databases**: Connect to CRM or product databases
3. **Add Analytics**: Track conversation metrics and outcomes
4. **Multi-language Support**: Add language detection and translation

## Security Considerations

- Keep API keys secure and never commit them to version control
- Use environment variables for sensitive credentials
- Implement rate limiting for production deployments
- Consider authentication for accessing the agent interface

## Resources

- [LiveKit Agents Documentation](https://docs.livekit.io/agents/)
- [Cerebras Inference Documentation](https://inference-docs.cerebras.ai/)
- [Cartesia TTS Documentation](https://docs.cartesia.ai/)
- [Reference Implementation](https://inference-docs.cerebras.ai/cookbook/agents/sales-agent-cerebras-livekit)

## License

[Specify your license here]

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

For issues or questions:
- Open an issue in this repository
- Check the reference documentation
- Review LiveKit community resources

---

**Note**: This is an experimental project demonstrating AI voice agent capabilities. Ensure compliance with applicable regulations and obtain user consent before deploying in production environments.
