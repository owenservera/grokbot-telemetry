# sandbox_telemetry_parse — 2026-12-15 23:02:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3049518 lines=6676
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2974 |
| `process_role_sample` | 2974 |
| `store_fuse_start` | 718 |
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
| `chromeBrowserPssKb` | {'int': 2974} |
| `chromeGpuPssKb` | {'int': 2974} |
| `chromeOtherPssKb` | {'int': 2974} |
| `chromeProcesses` | {'int': 2974} |
| `chromeProfiles` | {'int': 2974} |
| `chromeRendererMaxPssKb` | {'int': 2974} |
| `chromeRendererPssKb` | {'int': 2974} |
| `chromeRenderers` | {'int': 2974} |
| `chromeTabs` | {'int': 2974} |
| `chromeTabsProbedProfiles` | {'int': 2974} |
| `chromeUtilityPssKb` | {'int': 2974} |
| `desktopPssKb` | {'int': 2974} |
| `hostPssKb` | {'int': 2974} |
| `kind` | {'str': 2974} |
| `memAvailableKb` | {'int': 2974} |
| `memTotalKb` | {'int': 2974} |
| `otherPssKb` | {'int': 2974} |
| `processes` | {'int': 2974} |
| `pssFallbackProcesses` | {'int': 2974} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2974} |
| `boundedLogPssKb` | {'int': 2974} |
| `boxNodeOtherPssKb` | {'int': 2974} |
| `cookiePersistPssKb` | {'int': 2974} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2974} |
| `execDaemonWindowProcesses` | {'int': 2974} |
| `execDaemonWindowPssKb` | {'int': 2974} |
| `kind` | {'str': 2974} |
| `playwrightServerPssKb` | {'int': 2974} |
| `playwrightWorkerPssKb` | {'int': 2974} |
| `sandHostPssKb` | {'int': 2974} |
| `sessionSyncPssKb` | {'int': 2974} |
| `supervisorPssKb` | {'int': 2974} |
| `uaGovernorPssKb` | {'int': 2974} |
| `unrecognizedNodeProcesses` | {'int': 2974} |
| `unrecognizedNodePssKb` | {'int': 2974} |
| `webBotAuthPssKb` | {'int': 2974} |
| `windowRouterPssKb` | {'int': 2974} |
| `xfcePanelPssKb` | {'int': 2974} |
| `xvfbPssKb` | {'int': 2974} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 718} |
| `kind` | {'str': 718} |
| `source` | {'str': 718} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2974 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
