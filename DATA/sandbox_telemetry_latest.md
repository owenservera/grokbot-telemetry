# sandbox_telemetry_parse — 2026-12-22 02:06:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7130590 lines=15463
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6958 |
| `process_role_sample` | 6958 |
| `store_fuse_start` | 1535 |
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
| `chromeBrowserPssKb` | {'int': 6958} |
| `chromeGpuPssKb` | {'int': 6958} |
| `chromeOtherPssKb` | {'int': 6958} |
| `chromeProcesses` | {'int': 6958} |
| `chromeProfiles` | {'int': 6958} |
| `chromeRendererMaxPssKb` | {'int': 6958} |
| `chromeRendererPssKb` | {'int': 6958} |
| `chromeRenderers` | {'int': 6958} |
| `chromeTabs` | {'int': 6958} |
| `chromeTabsProbedProfiles` | {'int': 6958} |
| `chromeUtilityPssKb` | {'int': 6958} |
| `desktopPssKb` | {'int': 6958} |
| `hostPssKb` | {'int': 6958} |
| `kind` | {'str': 6958} |
| `memAvailableKb` | {'int': 6958} |
| `memTotalKb` | {'int': 6958} |
| `otherPssKb` | {'int': 6958} |
| `processes` | {'int': 6958} |
| `pssFallbackProcesses` | {'int': 6958} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6958} |
| `boundedLogPssKb` | {'int': 6958} |
| `boxNodeOtherPssKb` | {'int': 6958} |
| `cookiePersistPssKb` | {'int': 6958} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6958} |
| `execDaemonWindowProcesses` | {'int': 6958} |
| `execDaemonWindowPssKb` | {'int': 6958} |
| `kind` | {'str': 6958} |
| `playwrightServerPssKb` | {'int': 6958} |
| `playwrightWorkerPssKb` | {'int': 6958} |
| `sandHostPssKb` | {'int': 6958} |
| `sessionSyncPssKb` | {'int': 6958} |
| `supervisorPssKb` | {'int': 6958} |
| `uaGovernorPssKb` | {'int': 6958} |
| `unrecognizedNodeProcesses` | {'int': 6958} |
| `unrecognizedNodePssKb` | {'int': 6958} |
| `webBotAuthPssKb` | {'int': 6958} |
| `windowRouterPssKb` | {'int': 6958} |
| `xfcePanelPssKb` | {'int': 6958} |
| `xvfbPssKb` | {'int': 6958} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1535} |
| `kind` | {'str': 1535} |
| `source` | {'str': 1535} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6958 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
