# gRPC & Protocol Buffers in Go — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go, Protocol Buffers (proto3), `google.golang.org/grpc`  
> **Goal**: Mastering gRPC services, streaming, interceptors, and error handling for technical interviews

---

## 1. Protocol Buffers (proto3) Definition

Protocol Buffers are a language-neutral, compact binary serialization format.

```protobuf
syntax = "proto3";

package user.v1;

option go_package = "github.com/myorg/myapp/gen/user/v1;userv1";

service UserService {
  rpc GetUser (GetUserRequest) returns (GetUserResponse);
  rpc StreamLogs (StreamLogsRequest) returns (stream LogMessage); // Server Streaming
}

message GetUserRequest {
  string id = 1;
}

message GetUserResponse {
  string id = 1;
  string name = 2;
  string email = 3;
}

message StreamLogsRequest {
  string service_name = 1;
}

message LogMessage {
  int64 timestamp = 1;
  string log_level = 2;
  string message = 3;
}
```

---

## 2. Implementing a gRPC Server in Go

```go
package main

import (
	"context"
	"net"
	"log"

	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/status"

	userv1 "github.com/myorg/myapp/gen/user/v1"
)

type UserServer struct {
	userv1.UnimplementedUserServiceServer
}

func (s *UserServer) GetUser(ctx context.Context, req *userv1.GetUserRequest) (*userv1.GetUserResponse, error) {
	if req.GetId() == "" {
		return nil, status.Error(codes.InvalidArgument, "user ID is required")
	}

	if req.GetId() != "123" {
		return nil, status.Error(codes.NotFound, "user not found")
	}

	return &userv1.GetUserResponse{
		Id:    "123",
		Name:  "Alice",
		Email: "alice@example.com",
	}, nil
}

func main() {
	lis, err := net.Listen("tcp", ":50051")
	if err != nil {
		log.Fatalf("failed to listen: %v", err)
	}

	grpcServer := grpc.NewServer(
		grpc.UnaryInterceptor(LoggingInterceptor),
	)
	userv1.RegisterUserServiceServer(grpcServer, &UserServer{})

	log.Println("gRPC Server listening on :50051")
	if err := grpcServer.Serve(lis); err != nil {
		log.Fatalf("failed to serve: %v", err)
	}
}
```

---

## 3. gRPC Interceptors (Middleware)

Interceptors allow logging, authentication, rate limiting, and recovery middleware for unary and streaming RPC calls.

```go
func LoggingInterceptor(
	ctx context.Context,
	req interface{},
	info *grpc.UnaryServerInfo,
	handler grpc.UnaryHandler,
) (interface{}, error) {
	log.Printf("[gRPC Method] %s", info.FullMethod)
	
	resp, err := handler(ctx, req)
	
	if err != nil {
		log.Printf("[gRPC Error] %s: %v", info.FullMethod, err)
	}
	
	return resp, err
}
```

---

## 4. gRPC vs REST / JSON Comparison

| Feature | gRPC | REST / JSON |
| :--- | :--- | :--- |
| **Protocol** | HTTP/2 (Multiplexed streams) | HTTP/1.1 or HTTP/2 |
| **Payload** | Protobuf Binary (Ultra-small) | JSON Text (Human readable, larger) |
| **Performance** | ~7x-10x faster serialization | Slower string parsing |
| **Streaming** | Client, Server, & Bidirectional | SSE (Server only) or WebSockets |
| **Code Gen** | Native (`protoc` compiler) | Manual or OpenAPI/Swagger |

---

## 5. Checklist
- [ ] Understand `proto3` syntax and field numbers
- [ ] Know how to implement Unary and Streaming gRPC handlers in Go
- [ ] Can write gRPC Server Interceptors for auth and logging
- [ ] Understand gRPC status codes (`codes.NotFound`, `codes.InvalidArgument`)
