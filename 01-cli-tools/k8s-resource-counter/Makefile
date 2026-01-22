.PHONY: build test lint clean docker

BINARY_NAME=k8s-resource-counter
VERSION?=0.1.0

build:
	@echo "Building $(BINARY_NAME)..."
	@go build -o bin/$(BINARY_NAME) ./cmd/k8s-resource-counter

test:
	@echo "Running tests..."
	@go test ./... -v -cover

lint:
	@echo "Linting..."
	@golangci-lint run

clean:
	@echo "Cleaning..."
	@rm -rf bin/ dist/

docker:
	@echo "Building Docker image..."
	@docker build -t $(BINARY_NAME):$(VERSION) .

help:
	@echo "Available targets:"
	@echo "  build    - Build the binary"
	@echo "  test     - Run tests"
	@echo "  lint     - Run linter"
	@echo "  clean    - Clean build artifacts"
	@echo "  docker   - Build Docker image"