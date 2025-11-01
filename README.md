# turtle-net

TortoiseOS DeFi Project on Sui

## Getting Started

```bash
# Install dependencies
bun install

# Start services
docker compose up -d

# Initialize Sui
task sui:init

# Start development server
bun run dev
```

## Features

- ✅ Next.js 14 Web App
- ✅ Express API Server
- ✅ Sui Move Smart Contracts
- ✅ Magic UI Components
- ✅ Docker Configuration

## Project Structure

```
turtle-net/
├── apps/
│   ├── web/          # Next.js frontend
│   └── api/          # Express API
├── packages/
│   ├── core/         # Core utilities
│   ├── sdk/          # Sui SDK wrapper
│   └── ui/           # Magic UI components
├── move/            # Sui Move contracts
└── docker/          # Docker configs
```

## Documentation

- [TortoiseOS Docs](https://github.com/tortoise-os/bun-move)
- [Sui Documentation](https://docs.sui.io)

## License

MIT
