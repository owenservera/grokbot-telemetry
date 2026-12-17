# sandbox_telemetry_parse — 2026-12-17 08:13:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4539560 lines=9869
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4426 |
| `process_role_sample` | 4426 |
| `store_fuse_start` | 1007 |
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
| `chromeBrowserPssKb` | {'int': 4426} |
| `chromeGpuPssKb` | {'int': 4426} |
| `chromeOtherPssKb` | {'int': 4426} |
| `chromeProcesses` | {'int': 4426} |
| `chromeProfiles` | {'int': 4426} |
| `chromeRendererMaxPssKb` | {'int': 4426} |
| `chromeRendererPssKb` | {'int': 4426} |
| `chromeRenderers` | {'int': 4426} |
| `chromeTabs` | {'int': 4426} |
| `chromeTabsProbedProfiles` | {'int': 4426} |
| `chromeUtilityPssKb` | {'int': 4426} |
| `desktopPssKb` | {'int': 4426} |
| `hostPssKb` | {'int': 4426} |
| `kind` | {'str': 4426} |
| `memAvailableKb` | {'int': 4426} |
| `memTotalKb` | {'int': 4426} |
| `otherPssKb` | {'int': 4426} |
| `processes` | {'int': 4426} |
| `pssFallbackProcesses` | {'int': 4426} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4426} |
| `boundedLogPssKb` | {'int': 4426} |
| `boxNodeOtherPssKb` | {'int': 4426} |
| `cookiePersistPssKb` | {'int': 4426} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4426} |
| `execDaemonWindowProcesses` | {'int': 4426} |
| `execDaemonWindowPssKb` | {'int': 4426} |
| `kind` | {'str': 4426} |
| `playwrightServerPssKb` | {'int': 4426} |
| `playwrightWorkerPssKb` | {'int': 4426} |
| `sandHostPssKb` | {'int': 4426} |
| `sessionSyncPssKb` | {'int': 4426} |
| `supervisorPssKb` | {'int': 4426} |
| `uaGovernorPssKb` | {'int': 4426} |
| `unrecognizedNodeProcesses` | {'int': 4426} |
| `unrecognizedNodePssKb` | {'int': 4426} |
| `webBotAuthPssKb` | {'int': 4426} |
| `windowRouterPssKb` | {'int': 4426} |
| `xfcePanelPssKb` | {'int': 4426} |
| `xvfbPssKb` | {'int': 4426} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1007} |
| `kind` | {'str': 1007} |
| `source` | {'str': 1007} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4426 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
