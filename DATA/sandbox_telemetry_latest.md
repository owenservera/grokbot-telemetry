# sandbox_telemetry_parse — 2026-12-21 16:40:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6723164 lines=14585
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6559 |
| `process_role_sample` | 6559 |
| `store_fuse_start` | 1455 |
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
| `chromeBrowserPssKb` | {'int': 6559} |
| `chromeGpuPssKb` | {'int': 6559} |
| `chromeOtherPssKb` | {'int': 6559} |
| `chromeProcesses` | {'int': 6559} |
| `chromeProfiles` | {'int': 6559} |
| `chromeRendererMaxPssKb` | {'int': 6559} |
| `chromeRendererPssKb` | {'int': 6559} |
| `chromeRenderers` | {'int': 6559} |
| `chromeTabs` | {'int': 6559} |
| `chromeTabsProbedProfiles` | {'int': 6559} |
| `chromeUtilityPssKb` | {'int': 6559} |
| `desktopPssKb` | {'int': 6559} |
| `hostPssKb` | {'int': 6559} |
| `kind` | {'str': 6559} |
| `memAvailableKb` | {'int': 6559} |
| `memTotalKb` | {'int': 6559} |
| `otherPssKb` | {'int': 6559} |
| `processes` | {'int': 6559} |
| `pssFallbackProcesses` | {'int': 6559} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6559} |
| `boundedLogPssKb` | {'int': 6559} |
| `boxNodeOtherPssKb` | {'int': 6559} |
| `cookiePersistPssKb` | {'int': 6559} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6559} |
| `execDaemonWindowProcesses` | {'int': 6559} |
| `execDaemonWindowPssKb` | {'int': 6559} |
| `kind` | {'str': 6559} |
| `playwrightServerPssKb` | {'int': 6559} |
| `playwrightWorkerPssKb` | {'int': 6559} |
| `sandHostPssKb` | {'int': 6559} |
| `sessionSyncPssKb` | {'int': 6559} |
| `supervisorPssKb` | {'int': 6559} |
| `uaGovernorPssKb` | {'int': 6559} |
| `unrecognizedNodeProcesses` | {'int': 6559} |
| `unrecognizedNodePssKb` | {'int': 6559} |
| `webBotAuthPssKb` | {'int': 6559} |
| `windowRouterPssKb` | {'int': 6559} |
| `xfcePanelPssKb` | {'int': 6559} |
| `xvfbPssKb` | {'int': 6559} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1455} |
| `kind` | {'str': 1455} |
| `source` | {'str': 1455} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6559 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
