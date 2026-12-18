# sandbox_telemetry_parse — 2026-12-18 01:56:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5335665 lines=11577
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5202 |
| `process_role_sample` | 5202 |
| `store_fuse_start` | 1163 |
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
| `chromeBrowserPssKb` | {'int': 5202} |
| `chromeGpuPssKb` | {'int': 5202} |
| `chromeOtherPssKb` | {'int': 5202} |
| `chromeProcesses` | {'int': 5202} |
| `chromeProfiles` | {'int': 5202} |
| `chromeRendererMaxPssKb` | {'int': 5202} |
| `chromeRendererPssKb` | {'int': 5202} |
| `chromeRenderers` | {'int': 5202} |
| `chromeTabs` | {'int': 5202} |
| `chromeTabsProbedProfiles` | {'int': 5202} |
| `chromeUtilityPssKb` | {'int': 5202} |
| `desktopPssKb` | {'int': 5202} |
| `hostPssKb` | {'int': 5202} |
| `kind` | {'str': 5202} |
| `memAvailableKb` | {'int': 5202} |
| `memTotalKb` | {'int': 5202} |
| `otherPssKb` | {'int': 5202} |
| `processes` | {'int': 5202} |
| `pssFallbackProcesses` | {'int': 5202} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5202} |
| `boundedLogPssKb` | {'int': 5202} |
| `boxNodeOtherPssKb` | {'int': 5202} |
| `cookiePersistPssKb` | {'int': 5202} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5202} |
| `execDaemonWindowProcesses` | {'int': 5202} |
| `execDaemonWindowPssKb` | {'int': 5202} |
| `kind` | {'str': 5202} |
| `playwrightServerPssKb` | {'int': 5202} |
| `playwrightWorkerPssKb` | {'int': 5202} |
| `sandHostPssKb` | {'int': 5202} |
| `sessionSyncPssKb` | {'int': 5202} |
| `supervisorPssKb` | {'int': 5202} |
| `uaGovernorPssKb` | {'int': 5202} |
| `unrecognizedNodeProcesses` | {'int': 5202} |
| `unrecognizedNodePssKb` | {'int': 5202} |
| `webBotAuthPssKb` | {'int': 5202} |
| `windowRouterPssKb` | {'int': 5202} |
| `xfcePanelPssKb` | {'int': 5202} |
| `xvfbPssKb` | {'int': 5202} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1163} |
| `kind` | {'str': 1163} |
| `source` | {'str': 1163} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5202 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
