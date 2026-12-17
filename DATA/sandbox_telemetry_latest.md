# sandbox_telemetry_parse — 2026-12-17 06:19:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4448306 lines=9674
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4337 |
| `process_role_sample` | 4337 |
| `store_fuse_start` | 990 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4337} |
| `chromeGpuPssKb` | {'int': 4337} |
| `chromeOtherPssKb` | {'int': 4337} |
| `chromeProcesses` | {'int': 4337} |
| `chromeProfiles` | {'int': 4337} |
| `chromeRendererMaxPssKb` | {'int': 4337} |
| `chromeRendererPssKb` | {'int': 4337} |
| `chromeRenderers` | {'int': 4337} |
| `chromeTabs` | {'int': 4337} |
| `chromeTabsProbedProfiles` | {'int': 4337} |
| `chromeUtilityPssKb` | {'int': 4337} |
| `desktopPssKb` | {'int': 4337} |
| `hostPssKb` | {'int': 4337} |
| `kind` | {'str': 4337} |
| `memAvailableKb` | {'int': 4337} |
| `memTotalKb` | {'int': 4337} |
| `otherPssKb` | {'int': 4337} |
| `processes` | {'int': 4337} |
| `pssFallbackProcesses` | {'int': 4337} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4337} |
| `boundedLogPssKb` | {'int': 4337} |
| `boxNodeOtherPssKb` | {'int': 4337} |
| `cookiePersistPssKb` | {'int': 4337} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4337} |
| `execDaemonWindowProcesses` | {'int': 4337} |
| `execDaemonWindowPssKb` | {'int': 4337} |
| `kind` | {'str': 4337} |
| `playwrightServerPssKb` | {'int': 4337} |
| `playwrightWorkerPssKb` | {'int': 4337} |
| `sandHostPssKb` | {'int': 4337} |
| `sessionSyncPssKb` | {'int': 4337} |
| `supervisorPssKb` | {'int': 4337} |
| `uaGovernorPssKb` | {'int': 4337} |
| `unrecognizedNodeProcesses` | {'int': 4337} |
| `unrecognizedNodePssKb` | {'int': 4337} |
| `webBotAuthPssKb` | {'int': 4337} |
| `windowRouterPssKb` | {'int': 4337} |
| `xfcePanelPssKb` | {'int': 4337} |
| `xvfbPssKb` | {'int': 4337} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 990} |
| `kind` | {'str': 990} |
| `source` | {'str': 990} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4337 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
