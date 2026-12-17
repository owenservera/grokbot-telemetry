# sandbox_telemetry_parse — 2026-12-17 10:14:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4627804 lines=10058
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4512 |
| `process_role_sample` | 4512 |
| `store_fuse_start` | 1024 |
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
| `chromeBrowserPssKb` | {'int': 4512} |
| `chromeGpuPssKb` | {'int': 4512} |
| `chromeOtherPssKb` | {'int': 4512} |
| `chromeProcesses` | {'int': 4512} |
| `chromeProfiles` | {'int': 4512} |
| `chromeRendererMaxPssKb` | {'int': 4512} |
| `chromeRendererPssKb` | {'int': 4512} |
| `chromeRenderers` | {'int': 4512} |
| `chromeTabs` | {'int': 4512} |
| `chromeTabsProbedProfiles` | {'int': 4512} |
| `chromeUtilityPssKb` | {'int': 4512} |
| `desktopPssKb` | {'int': 4512} |
| `hostPssKb` | {'int': 4512} |
| `kind` | {'str': 4512} |
| `memAvailableKb` | {'int': 4512} |
| `memTotalKb` | {'int': 4512} |
| `otherPssKb` | {'int': 4512} |
| `processes` | {'int': 4512} |
| `pssFallbackProcesses` | {'int': 4512} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4512} |
| `boundedLogPssKb` | {'int': 4512} |
| `boxNodeOtherPssKb` | {'int': 4512} |
| `cookiePersistPssKb` | {'int': 4512} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4512} |
| `execDaemonWindowProcesses` | {'int': 4512} |
| `execDaemonWindowPssKb` | {'int': 4512} |
| `kind` | {'str': 4512} |
| `playwrightServerPssKb` | {'int': 4512} |
| `playwrightWorkerPssKb` | {'int': 4512} |
| `sandHostPssKb` | {'int': 4512} |
| `sessionSyncPssKb` | {'int': 4512} |
| `supervisorPssKb` | {'int': 4512} |
| `uaGovernorPssKb` | {'int': 4512} |
| `unrecognizedNodeProcesses` | {'int': 4512} |
| `unrecognizedNodePssKb` | {'int': 4512} |
| `webBotAuthPssKb` | {'int': 4512} |
| `windowRouterPssKb` | {'int': 4512} |
| `xfcePanelPssKb` | {'int': 4512} |
| `xvfbPssKb` | {'int': 4512} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1024} |
| `kind` | {'str': 1024} |
| `source` | {'str': 1024} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4512 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
