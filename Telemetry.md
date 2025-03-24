
![demo-gif](https://github.com/user-attachments/assets/afe95df6-d2ed-422c-9c92-7e26fa4634e7)

# Introducing Telemetry Tracing in `membrane_core v1.2`
Observability is a crucial aspect of any modern media pipeline, and we’re excited to introduce a new feature that enhances visibility into Membrane's inner workings — **:telemetry events for Membrane Components**!

 With this new capability, you can monitor and analyze component interactions in real-time, gaining valuable insights into performance and potential bottlenecks.


## Why Telemetry Tracing?

Membrane is designed to build highly efficient multimedia pipelines, but as complexity grows, debugging and performance tuning can become challenging. Telemetry Tracing provides:

- **Real-time insights** into component execution
- **Detailed breakdown** of component execution, with a customizable level of granularity down to tracing each callback execution
- **Performance monitoring** to detect slow operations
- **Seamless integration** with Grafana for visualization

## Visualizing Traces in Grafana with PromEx

[PromEx](https://github.com/akoutmos/prom_ex) is an Elixir library that simplifies exposing application metrics and traces to Prometheus and Grafana. It provides a plug-and-play approach for integrating with various Elixir components, making it easy to monitor and analyze system performance. By leveraging PromEx, Membrane users can now seamlessly visualize telemetry data in Grafana without extensive manual configuration.

To make the most of these traces, we've created a **[PromEx plugin](https://github.com/membraneframework-labs/membrane_promex)** to seamlessly integrate Membrane's telemetry and tracing data into Grafana. It enables developers to inspect component-level telemetry in a structured and visually appealing format. By leveraging Grafana dashboards, you can track e.g. execution time of callbacks in your Membrane pipeline.

## Demo Project

To showcase this feature, we've prepared a demo project: [Membrane Promex Demo](https://github.com/membraneframework-labs/membrane_promex_demo). This project demonstrates how to:

- Enable telemetry events in Membrane pipeline
- Collect and export traces of all Membrane components and their callbacks
- Deploy to [Fly.io](http://fly.io) with a single command 
- Visualize them using out-of-the-box Grafana instance provided by [Fly.io](http://fly.io)

## Getting Started

To enable telemetry in your Membrane project, follow these steps:

1. **Configure telemetry** in your `config.exs` according to your needs. Follow [Membrane.Telemetry](https://hexdocs.pm/membrane_core/Membrane.Telemetry.html) if uncertain what to trace:
   ```elixir
    config :membrane_core,
      telemetry_flags: [
        tracked_callbacks: [
          bin: :all,
          element:  :all,
          pipeline: :all
        ]
      ]
   ```
2. **Use simple Console reporter** to gain telemetric insight:
   ```elixir
   Telemetry.Metrics.ConsoleReporter.start_link(metrics: [
      Telemetry.Metrics.last_value("membrane.element.handle_buffer.stop.duration")
   ])
   ```

3. **Or Integrate PromEx** to expose telemetry data to external metrics server:
   ```elixir
   defmodule MyApp.PromEx do
     use PromEx, otp_app: :my_app

     def plugins do
       [...
          Membrame.PromEx
       ...]
     end
   end
   ```
4. **Set up [Grafana dashboard](https://github.com/membraneframework-labs/membrane_promex/blob/master/dashboard.json)** to consume and visualize the trace data.

Check out the [Membrane PromEx Demo](https://github.com/membraneframework-labs/membrane_promex_demo) and our [PromEx plugin for Membrane](https://github.com/membraneframework-labs/membrane_promex) for more information

