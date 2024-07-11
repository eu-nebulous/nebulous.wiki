## Introduction

This document describes the events which need to be published in order to create predicted events which are described in the [Monitoring Interface](https://openproject.nebulouscloud.eu/projects/nebulous-collaboration-hub/wiki/monitoringdata-interface).

## General description of the process

It is assumed that there exists at least one prediction method and one prediction orchestrator component, for all messages discussed below. In the case of a single prediction method which publishes directly &#39;final&#39; predicted events, the sequence below can be disregarded, and configuration values be used instead (for the prediction horizon and the number of prediction intervals ahead to be generated) and only one `start_forecasting`, type I message.

Each prediction method is assumed to generate one prediction per metric, and as many predictions in the future as it is being directed. The first time point to create predictions for is known as &#39;epoch start&#39; and the interval between this and the next prediction (as well as the interval between any two predictions) is the &#39;prediction horizon&#39;. The prediction horizon is chosen taking into account the minimum time required for an adaptation. A prediction sent for a timepoint which is closer in time than the length of the prediction horizon (e.g a prediction for a metric value in 1 minute, with the prediction horizon equal to 2 minutes), is not useful and should be disregarded.

## Example

For example, assuming epoch start at 1705046500, and a prediction horizon of 120 (2 minutes), and a requested number of forward predictions equal to 5 (all this data is present in Type I messages below), a method should generate - as soon as possible - predictions for time points 1705046620,1705046740,1705046860,1705046980,1705047100. Supposing that predictions for these timepoints are generated at timepoint 1705046750, this means that the first two predictions are not to be used (as obsolete) and the third one will also not be used (as it is a prediction for a metric value in 1705046860-1705046750=110 seconds &lt; prediction horizon which is 120 seconds), leaving only the last two predictions usable.

## Message Sequence and Types

The  sequence of the messages which are published is described below.

### Type I messages

The first type of event which should be sent to any method is the `start_forecasting` event, specifying the metrics the particular method should predict. This message should be sent to the `eu.nebulouscloud.forecasting.start_forecasting.{prediction_method_name}` topic, where `prediction_method_name` is a placeholder.

```json
{
    "application_name": "_Application1",
    "metrics": ["cpu_usage"],
    "timestamp": 1705046535,
    "epoch_start": 1705046500,
    "number_of_forward_predictions": 5,
    "prediction_horizon": 120
}
```

<figure class="table op-uc-figure_align-center op-uc-figure"><table class="op-uc-table"><tbody><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell"><strong>Field Name</strong></td><td class="op-uc-p op-uc-table--cell"><strong>Type</strong></td><td class="op-uc-p op-uc-table--cell"><strong>Description</strong></td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell">name</td><td class="op-uc-p op-uc-table--cell">String</td><td class="op-uc-p op-uc-table--cell">The name of the application for which to start forecasting</td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell">metrics</td><td class="op-uc-p op-uc-table--cell">JSON Array</td><td class="op-uc-p op-uc-table--cell">A json array with String entries, each entry specifying a metric for which to start generating predictions</td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell">timestamp</td><td class="op-uc-p op-uc-table--cell">Integer</td><td class="op-uc-p op-uc-table--cell">The epoch time when the message is sent</td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell">epoch_start</td><td class="op-uc-p op-uc-table--cell">Integer</td><td class="op-uc-p op-uc-table--cell">The first timepoint for which to generate predictions</td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell">number_of_forward_predictions</td><td class="op-uc-p op-uc-table--cell">Integer</td><td class="op-uc-p op-uc-table--cell">The number of predictions to generate per metric</td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell">prediction_horizon</td><td class="op-uc-p op-uc-table--cell">Integer</td><td class="op-uc-p op-uc-table--cell">The time in seconds between each of the predictions</td></tr></tbody></table></figure>

### Type II messages

Following the reception of a `start_forecasting` event, the method should start generating predictions having the format of Type II messages in the [monitoring data interface](https://openproject.nebulouscloud.eu/projects/nebulous-collaboration-hub/wiki/monitoringdata-interface). These messages should be published to the `eu.nebulouscloud.monitoring.preliminary_predicted.{prediction_method_name}.{metric_name}` topic, where `prediction_method_name` and `metric_name` are placeholders.

### Type III messages

The `stop_forecasting` event is not mandatory, but it signals that a method should cease producing predictions (e.g when it does not have a satisfactory performance).This message should be sent to the `eu.nebulouscloud.forecasting.stop_forecasting.{prediction_method_name}` topic, where `prediction_method_name` is a placeholder.

```json
{
    "application_name": "_Application1",
    "metrics": ["cpu_usage"],
    "timestamp": 1705046535,
}
```

<figure class="table op-uc-figure_align-center op-uc-figure"><table class="op-uc-table"><tbody><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell"><strong>Field Name</strong></td><td class="op-uc-p op-uc-table--cell"><strong>Type</strong></td><td class="op-uc-p op-uc-table--cell"><strong>Description</strong></td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell">name</td><td class="op-uc-p op-uc-table--cell">String</td><td class="op-uc-p op-uc-table--cell">The name of the application for which to stop forecasting</td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell">metrics</td><td class="op-uc-p op-uc-table--cell">JSON Array</td><td class="op-uc-p op-uc-table--cell">A json array with String entries, each entry specifying a metric for which to stop predictions</td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell">timestamp</td><td class="op-uc-p op-uc-table--cell">Integer</td><td class="op-uc-p op-uc-table--cell">The epoch time when the message is sent</td></tr></tbody></table></figure>

### Type IV messages

The `metric_list` event is not mandatory, and is identical to message type III of the [SLO-Severity based Violation Detector Interface](https://openproject.nebulouscloud.eu/projects/nebulous-collaboration-hub/wiki/slo-severity-based-violation-detector). When such an event is received by a metric method, it can be used to configure the limits of the predictions, to take into account the minimum and maximum value of the metric which is to be predicted.