# sandbox_telemetry_parse — 2026-12-16 18:02:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3882867 lines=8462
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3786 |
| `process_role_sample` | 3786 |
| `store_fuse_start` | 880 |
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
| `chromeBrowserPssKb` | {'int': 3786} |
| `chromeGpuPssKb` | {'int': 3786} |
| `chromeOtherPssKb` | {'int': 3786} |
| `chromeProcesses` | {'int': 3786} |
| `chromeProfiles` | {'int': 3786} |
| `chromeRendererMaxPssKb` | {'int': 3786} |
| `chromeRendererPssKb` | {'int': 3786} |
| `chromeRenderers` | {'int': 3786} |
| `chromeTabs` | {'int': 3786} |
| `chromeTabsProbedProfiles` | {'int': 3786} |
| `chromeUtilityPssKb` | {'int': 3786} |
| `desktopPssKb` | {'int': 3786} |
| `hostPssKb` | {'int': 3786} |
| `kind` | {'str': 3786} |
| `memAvailableKb` | {'int': 3786} |
| `memTotalKb` | {'int': 3786} |
| `otherPssKb` | {'int': 3786} |
| `processes` | {'int': 3786} |
| `pssFallbackProcesses` | {'int': 3786} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3786} |
| `boundedLogPssKb` | {'int': 3786} |
| `boxNodeOtherPssKb` | {'int': 3786} |
| `cookiePersistPssKb` | {'int': 3786} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3786} |
| `execDaemonWindowProcesses` | {'int': 3786} |
| `execDaemonWindowPssKb` | {'int': 3786} |
| `kind` | {'str': 3786} |
| `playwrightServerPssKb` | {'int': 3786} |
| `playwrightWorkerPssKb` | {'int': 3786} |
| `sandHostPssKb` | {'int': 3786} |
| `sessionSyncPssKb` | {'int': 3786} |
| `supervisorPssKb` | {'int': 3786} |
| `uaGovernorPssKb` | {'int': 3786} |
| `unrecognizedNodeProcesses` | {'int': 3786} |
| `unrecognizedNodePssKb` | {'int': 3786} |
| `webBotAuthPssKb` | {'int': 3786} |
| `windowRouterPssKb` | {'int': 3786} |
| `xfcePanelPssKb` | {'int': 3786} |
| `xvfbPssKb` | {'int': 3786} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 880} |
| `kind` | {'str': 880} |
| `source` | {'str': 880} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3786 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
