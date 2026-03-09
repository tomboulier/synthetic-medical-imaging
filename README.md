# Synthetic Medical Imaging

A research framework for generating and evaluating synthetic medical images using deep generative models.

Developed in the context of the **PFDS project** (*Programme de Formation des Données de Santé*), in collaboration with the [Health Data Hub](https://www.health-data-hub.fr/) and the [TIMC laboratory](https://www.timc.fr/) (UMR 5525 CNRS/UGA).

## Overview

This framework addresses a core challenge in medical AI: the scarcity of annotated medical imaging data. It provides tools to:

- **Measure dataset variability** — quantify how diverse a training set is, using ResNet-18 feature embeddings
- **Train generative models** — currently supports DDPM (Denoising Diffusion Probabilistic Models); GAN and VAE support planned
- **Evaluate generation quality** — using Fréchet Inception Distance (FID) and other similarity metrics

## Architecture

The project follows **Clean Architecture** principles, with strict separation between domain logic and infrastructure:

```
src/
├── domain/                    # Framework-agnostic business logic
│   ├── entities/              # Protocols: Dataset, Tensor, Metrics
│   ├── interfaces/            # Abstract base classes
│   └── use_cases/             # Experiment orchestrator
└── infrastructure/            # Concrete implementations
    ├── loaders.py             # Dataset loading (MedMNIST)
    ├── metrics.py             # Variability (ResNet MSD) & similarity (FID)
    ├── datasets.py            # Dataset adapters
    └── tensorflow/            # DDPM + U-Net (TensorFlow/Keras)
```

## Usage

### Installation

```bash
make install
```

### Run an experiment

```bash
make run
# Or with a custom config:
uv run python main.py -c path/to/config.toml
```

### Docker

```bash
make docker-build
make docker-run
```

### Tests

```bash
uv run pytest tests/
```

## Configuration

Experiments are defined in TOML files:

```toml
[experiment]
datasets = ["BloodMNIST", "OrganCMNIST", "DermaMNIST"]
max_samples = 10000
image_size = 224
```

## Roadmap

- [ ] GAN and VAE architectures
- [ ] Medical imaging-specific variability/similarity metrics
- [ ] Support for real clinical data (CHU Grenoble data warehouse)
- [ ] Privacy-preserving evaluation (in collaboration with INRIA Privatics)
- [ ] 3D medical imaging support

## License

To be defined.
