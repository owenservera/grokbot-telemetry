# sandbox_telemetry_parse — 2026-12-15 04:39:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2253848 lines=4949
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2200 |
| `process_role_sample` | 2200 |
| `store_fuse_start` | 541 |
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
| `chromeBrowserPssKb` | {'int': 2200} |
| `chromeGpuPssKb` | {'int': 2200} |
| `chromeOtherPssKb` | {'int': 2200} |
| `chromeProcesses` | {'int': 2200} |
| `chromeProfiles` | {'int': 2200} |
| `chromeRendererMaxPssKb` | {'int': 2200} |
| `chromeRendererPssKb` | {'int': 2200} |
| `chromeRenderers` | {'int': 2200} |
| `chromeTabs` | {'int': 2200} |
| `chromeTabsProbedProfiles` | {'int': 2200} |
| `chromeUtilityPssKb` | {'int': 2200} |
| `desktopPssKb` | {'int': 2200} |
| `hostPssKb` | {'int': 2200} |
| `kind` | {'str': 2200} |
| `memAvailableKb` | {'int': 2200} |
| `memTotalKb` | {'int': 2200} |
| `otherPssKb` | {'int': 2200} |
| `processes` | {'int': 2200} |
| `pssFallbackProcesses` | {'int': 2200} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2200} |
| `boundedLogPssKb` | {'int': 2200} |
| `boxNodeOtherPssKb` | {'int': 2200} |
| `cookiePersistPssKb` | {'int': 2200} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2200} |
| `execDaemonWindowProcesses` | {'int': 2200} |
| `execDaemonWindowPssKb` | {'int': 2200} |
| `kind` | {'str': 2200} |
| `playwrightServerPssKb` | {'int': 2200} |
| `playwrightWorkerPssKb` | {'int': 2200} |
| `sandHostPssKb` | {'int': 2200} |
| `sessionSyncPssKb` | {'int': 2200} |
| `supervisorPssKb` | {'int': 2200} |
| `uaGovernorPssKb` | {'int': 2200} |
| `unrecognizedNodeProcesses` | {'int': 2200} |
| `unrecognizedNodePssKb` | {'int': 2200} |
| `webBotAuthPssKb` | {'int': 2200} |
| `windowRouterPssKb` | {'int': 2200} |
| `xfcePanelPssKb` | {'int': 2200} |
| `xvfbPssKb` | {'int': 2200} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 541} |
| `kind` | {'str': 541} |
| `source` | {'str': 541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2200 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
