# sandbox_telemetry_parse — 2026-12-15 10:47:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2510285 lines=5512
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2449 |
| `process_role_sample` | 2449 |
| `store_fuse_start` | 606 |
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
| `chromeBrowserPssKb` | {'int': 2449} |
| `chromeGpuPssKb` | {'int': 2449} |
| `chromeOtherPssKb` | {'int': 2449} |
| `chromeProcesses` | {'int': 2449} |
| `chromeProfiles` | {'int': 2449} |
| `chromeRendererMaxPssKb` | {'int': 2449} |
| `chromeRendererPssKb` | {'int': 2449} |
| `chromeRenderers` | {'int': 2449} |
| `chromeTabs` | {'int': 2449} |
| `chromeTabsProbedProfiles` | {'int': 2449} |
| `chromeUtilityPssKb` | {'int': 2449} |
| `desktopPssKb` | {'int': 2449} |
| `hostPssKb` | {'int': 2449} |
| `kind` | {'str': 2449} |
| `memAvailableKb` | {'int': 2449} |
| `memTotalKb` | {'int': 2449} |
| `otherPssKb` | {'int': 2449} |
| `processes` | {'int': 2449} |
| `pssFallbackProcesses` | {'int': 2449} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2449} |
| `boundedLogPssKb` | {'int': 2449} |
| `boxNodeOtherPssKb` | {'int': 2449} |
| `cookiePersistPssKb` | {'int': 2449} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2449} |
| `execDaemonWindowProcesses` | {'int': 2449} |
| `execDaemonWindowPssKb` | {'int': 2449} |
| `kind` | {'str': 2449} |
| `playwrightServerPssKb` | {'int': 2449} |
| `playwrightWorkerPssKb` | {'int': 2449} |
| `sandHostPssKb` | {'int': 2449} |
| `sessionSyncPssKb` | {'int': 2449} |
| `supervisorPssKb` | {'int': 2449} |
| `uaGovernorPssKb` | {'int': 2449} |
| `unrecognizedNodeProcesses` | {'int': 2449} |
| `unrecognizedNodePssKb` | {'int': 2449} |
| `webBotAuthPssKb` | {'int': 2449} |
| `windowRouterPssKb` | {'int': 2449} |
| `xfcePanelPssKb` | {'int': 2449} |
| `xvfbPssKb` | {'int': 2449} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 606} |
| `kind` | {'str': 606} |
| `source` | {'str': 606} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2449 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
