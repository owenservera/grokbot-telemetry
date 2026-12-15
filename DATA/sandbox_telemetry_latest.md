# sandbox_telemetry_parse — 2026-12-15 14:05:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2656216 lines=5829
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2591 |
| `process_role_sample` | 2591 |
| `store_fuse_start` | 639 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2591} |
| `chromeGpuPssKb` | {'int': 2591} |
| `chromeOtherPssKb` | {'int': 2591} |
| `chromeProcesses` | {'int': 2591} |
| `chromeProfiles` | {'int': 2591} |
| `chromeRendererMaxPssKb` | {'int': 2591} |
| `chromeRendererPssKb` | {'int': 2591} |
| `chromeRenderers` | {'int': 2591} |
| `chromeTabs` | {'int': 2591} |
| `chromeTabsProbedProfiles` | {'int': 2591} |
| `chromeUtilityPssKb` | {'int': 2591} |
| `desktopPssKb` | {'int': 2591} |
| `hostPssKb` | {'int': 2591} |
| `kind` | {'str': 2591} |
| `memAvailableKb` | {'int': 2591} |
| `memTotalKb` | {'int': 2591} |
| `otherPssKb` | {'int': 2591} |
| `processes` | {'int': 2591} |
| `pssFallbackProcesses` | {'int': 2591} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2591} |
| `boundedLogPssKb` | {'int': 2591} |
| `boxNodeOtherPssKb` | {'int': 2591} |
| `cookiePersistPssKb` | {'int': 2591} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2591} |
| `execDaemonWindowProcesses` | {'int': 2591} |
| `execDaemonWindowPssKb` | {'int': 2591} |
| `kind` | {'str': 2591} |
| `playwrightServerPssKb` | {'int': 2591} |
| `playwrightWorkerPssKb` | {'int': 2591} |
| `sandHostPssKb` | {'int': 2591} |
| `sessionSyncPssKb` | {'int': 2591} |
| `supervisorPssKb` | {'int': 2591} |
| `uaGovernorPssKb` | {'int': 2591} |
| `unrecognizedNodeProcesses` | {'int': 2591} |
| `unrecognizedNodePssKb` | {'int': 2591} |
| `webBotAuthPssKb` | {'int': 2591} |
| `windowRouterPssKb` | {'int': 2591} |
| `xfcePanelPssKb` | {'int': 2591} |
| `xvfbPssKb` | {'int': 2591} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 639} |
| `kind` | {'str': 639} |
| `source` | {'str': 639} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2591 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
