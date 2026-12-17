# sandbox_telemetry_parse — 2026-12-17 11:37:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4699118 lines=10205
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4582 |
| `process_role_sample` | 4582 |
| `store_fuse_start` | 1031 |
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
| `chromeBrowserPssKb` | {'int': 4582} |
| `chromeGpuPssKb` | {'int': 4582} |
| `chromeOtherPssKb` | {'int': 4582} |
| `chromeProcesses` | {'int': 4582} |
| `chromeProfiles` | {'int': 4582} |
| `chromeRendererMaxPssKb` | {'int': 4582} |
| `chromeRendererPssKb` | {'int': 4582} |
| `chromeRenderers` | {'int': 4582} |
| `chromeTabs` | {'int': 4582} |
| `chromeTabsProbedProfiles` | {'int': 4582} |
| `chromeUtilityPssKb` | {'int': 4582} |
| `desktopPssKb` | {'int': 4582} |
| `hostPssKb` | {'int': 4582} |
| `kind` | {'str': 4582} |
| `memAvailableKb` | {'int': 4582} |
| `memTotalKb` | {'int': 4582} |
| `otherPssKb` | {'int': 4582} |
| `processes` | {'int': 4582} |
| `pssFallbackProcesses` | {'int': 4582} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4582} |
| `boundedLogPssKb` | {'int': 4582} |
| `boxNodeOtherPssKb` | {'int': 4582} |
| `cookiePersistPssKb` | {'int': 4582} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4582} |
| `execDaemonWindowProcesses` | {'int': 4582} |
| `execDaemonWindowPssKb` | {'int': 4582} |
| `kind` | {'str': 4582} |
| `playwrightServerPssKb` | {'int': 4582} |
| `playwrightWorkerPssKb` | {'int': 4582} |
| `sandHostPssKb` | {'int': 4582} |
| `sessionSyncPssKb` | {'int': 4582} |
| `supervisorPssKb` | {'int': 4582} |
| `uaGovernorPssKb` | {'int': 4582} |
| `unrecognizedNodeProcesses` | {'int': 4582} |
| `unrecognizedNodePssKb` | {'int': 4582} |
| `webBotAuthPssKb` | {'int': 4582} |
| `windowRouterPssKb` | {'int': 4582} |
| `xfcePanelPssKb` | {'int': 4582} |
| `xvfbPssKb` | {'int': 4582} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1031} |
| `kind` | {'str': 1031} |
| `source` | {'str': 1031} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4582 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
