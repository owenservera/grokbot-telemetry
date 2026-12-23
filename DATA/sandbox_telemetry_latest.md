# sandbox_telemetry_parse — 2026-12-23 07:59:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8378153 lines=18160
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8173 |
| `process_role_sample` | 8173 |
| `store_fuse_start` | 1802 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 8173} |
| `chromeGpuPssKb` | {'int': 8173} |
| `chromeOtherPssKb` | {'int': 8173} |
| `chromeProcesses` | {'int': 8173} |
| `chromeProfiles` | {'int': 8173} |
| `chromeRendererMaxPssKb` | {'int': 8173} |
| `chromeRendererPssKb` | {'int': 8173} |
| `chromeRenderers` | {'int': 8173} |
| `chromeTabs` | {'int': 8173} |
| `chromeTabsProbedProfiles` | {'int': 8173} |
| `chromeUtilityPssKb` | {'int': 8173} |
| `desktopPssKb` | {'int': 8173} |
| `hostPssKb` | {'int': 8173} |
| `kind` | {'str': 8173} |
| `memAvailableKb` | {'int': 8173} |
| `memTotalKb` | {'int': 8173} |
| `otherPssKb` | {'int': 8173} |
| `processes` | {'int': 8173} |
| `pssFallbackProcesses` | {'int': 8173} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8173} |
| `boundedLogPssKb` | {'int': 8173} |
| `boxNodeOtherPssKb` | {'int': 8173} |
| `cookiePersistPssKb` | {'int': 8173} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8173} |
| `execDaemonWindowProcesses` | {'int': 8173} |
| `execDaemonWindowPssKb` | {'int': 8173} |
| `kind` | {'str': 8173} |
| `playwrightServerPssKb` | {'int': 8173} |
| `playwrightWorkerPssKb` | {'int': 8173} |
| `sandHostPssKb` | {'int': 8173} |
| `sessionSyncPssKb` | {'int': 8173} |
| `supervisorPssKb` | {'int': 8173} |
| `uaGovernorPssKb` | {'int': 8173} |
| `unrecognizedNodeProcesses` | {'int': 8173} |
| `unrecognizedNodePssKb` | {'int': 8173} |
| `webBotAuthPssKb` | {'int': 8173} |
| `windowRouterPssKb` | {'int': 8173} |
| `xfcePanelPssKb` | {'int': 8173} |
| `xvfbPssKb` | {'int': 8173} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1802} |
| `kind` | {'str': 1802} |
| `source` | {'str': 1802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8173 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
