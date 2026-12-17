# sandbox_telemetry_parse — 2026-12-17 11:01:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4664583 lines=10135
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4548 |
| `process_role_sample` | 4548 |
| `store_fuse_start` | 1029 |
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
| `chromeBrowserPssKb` | {'int': 4548} |
| `chromeGpuPssKb` | {'int': 4548} |
| `chromeOtherPssKb` | {'int': 4548} |
| `chromeProcesses` | {'int': 4548} |
| `chromeProfiles` | {'int': 4548} |
| `chromeRendererMaxPssKb` | {'int': 4548} |
| `chromeRendererPssKb` | {'int': 4548} |
| `chromeRenderers` | {'int': 4548} |
| `chromeTabs` | {'int': 4548} |
| `chromeTabsProbedProfiles` | {'int': 4548} |
| `chromeUtilityPssKb` | {'int': 4548} |
| `desktopPssKb` | {'int': 4548} |
| `hostPssKb` | {'int': 4548} |
| `kind` | {'str': 4548} |
| `memAvailableKb` | {'int': 4548} |
| `memTotalKb` | {'int': 4548} |
| `otherPssKb` | {'int': 4548} |
| `processes` | {'int': 4548} |
| `pssFallbackProcesses` | {'int': 4548} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4548} |
| `boundedLogPssKb` | {'int': 4548} |
| `boxNodeOtherPssKb` | {'int': 4548} |
| `cookiePersistPssKb` | {'int': 4548} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4548} |
| `execDaemonWindowProcesses` | {'int': 4548} |
| `execDaemonWindowPssKb` | {'int': 4548} |
| `kind` | {'str': 4548} |
| `playwrightServerPssKb` | {'int': 4548} |
| `playwrightWorkerPssKb` | {'int': 4548} |
| `sandHostPssKb` | {'int': 4548} |
| `sessionSyncPssKb` | {'int': 4548} |
| `supervisorPssKb` | {'int': 4548} |
| `uaGovernorPssKb` | {'int': 4548} |
| `unrecognizedNodeProcesses` | {'int': 4548} |
| `unrecognizedNodePssKb` | {'int': 4548} |
| `webBotAuthPssKb` | {'int': 4548} |
| `windowRouterPssKb` | {'int': 4548} |
| `xfcePanelPssKb` | {'int': 4548} |
| `xvfbPssKb` | {'int': 4548} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1029} |
| `kind` | {'str': 1029} |
| `source` | {'str': 1029} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4548 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
