# sandbox_telemetry_parse — 2026-12-14 22:37:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1985498 lines=4376
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1938 |
| `process_role_sample` | 1938 |
| `store_fuse_start` | 492 |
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
| `chromeBrowserPssKb` | {'int': 1938} |
| `chromeGpuPssKb` | {'int': 1938} |
| `chromeOtherPssKb` | {'int': 1938} |
| `chromeProcesses` | {'int': 1938} |
| `chromeProfiles` | {'int': 1938} |
| `chromeRendererMaxPssKb` | {'int': 1938} |
| `chromeRendererPssKb` | {'int': 1938} |
| `chromeRenderers` | {'int': 1938} |
| `chromeTabs` | {'int': 1938} |
| `chromeTabsProbedProfiles` | {'int': 1938} |
| `chromeUtilityPssKb` | {'int': 1938} |
| `desktopPssKb` | {'int': 1938} |
| `hostPssKb` | {'int': 1938} |
| `kind` | {'str': 1938} |
| `memAvailableKb` | {'int': 1938} |
| `memTotalKb` | {'int': 1938} |
| `otherPssKb` | {'int': 1938} |
| `processes` | {'int': 1938} |
| `pssFallbackProcesses` | {'int': 1938} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1938} |
| `boundedLogPssKb` | {'int': 1938} |
| `boxNodeOtherPssKb` | {'int': 1938} |
| `cookiePersistPssKb` | {'int': 1938} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1938} |
| `execDaemonWindowProcesses` | {'int': 1938} |
| `execDaemonWindowPssKb` | {'int': 1938} |
| `kind` | {'str': 1938} |
| `playwrightServerPssKb` | {'int': 1938} |
| `playwrightWorkerPssKb` | {'int': 1938} |
| `sandHostPssKb` | {'int': 1938} |
| `sessionSyncPssKb` | {'int': 1938} |
| `supervisorPssKb` | {'int': 1938} |
| `uaGovernorPssKb` | {'int': 1938} |
| `unrecognizedNodeProcesses` | {'int': 1938} |
| `unrecognizedNodePssKb` | {'int': 1938} |
| `webBotAuthPssKb` | {'int': 1938} |
| `windowRouterPssKb` | {'int': 1938} |
| `xfcePanelPssKb` | {'int': 1938} |
| `xvfbPssKb` | {'int': 1938} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 492} |
| `kind` | {'str': 492} |
| `source` | {'str': 492} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1938 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
