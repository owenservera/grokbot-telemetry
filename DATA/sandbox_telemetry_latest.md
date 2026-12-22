# sandbox_telemetry_parse — 2026-12-22 05:31:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7277728 lines=15782
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7102 |
| `process_role_sample` | 7102 |
| `store_fuse_start` | 1566 |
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
| `chromeBrowserPssKb` | {'int': 7102} |
| `chromeGpuPssKb` | {'int': 7102} |
| `chromeOtherPssKb` | {'int': 7102} |
| `chromeProcesses` | {'int': 7102} |
| `chromeProfiles` | {'int': 7102} |
| `chromeRendererMaxPssKb` | {'int': 7102} |
| `chromeRendererPssKb` | {'int': 7102} |
| `chromeRenderers` | {'int': 7102} |
| `chromeTabs` | {'int': 7102} |
| `chromeTabsProbedProfiles` | {'int': 7102} |
| `chromeUtilityPssKb` | {'int': 7102} |
| `desktopPssKb` | {'int': 7102} |
| `hostPssKb` | {'int': 7102} |
| `kind` | {'str': 7102} |
| `memAvailableKb` | {'int': 7102} |
| `memTotalKb` | {'int': 7102} |
| `otherPssKb` | {'int': 7102} |
| `processes` | {'int': 7102} |
| `pssFallbackProcesses` | {'int': 7102} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7102} |
| `boundedLogPssKb` | {'int': 7102} |
| `boxNodeOtherPssKb` | {'int': 7102} |
| `cookiePersistPssKb` | {'int': 7102} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7102} |
| `execDaemonWindowProcesses` | {'int': 7102} |
| `execDaemonWindowPssKb` | {'int': 7102} |
| `kind` | {'str': 7102} |
| `playwrightServerPssKb` | {'int': 7102} |
| `playwrightWorkerPssKb` | {'int': 7102} |
| `sandHostPssKb` | {'int': 7102} |
| `sessionSyncPssKb` | {'int': 7102} |
| `supervisorPssKb` | {'int': 7102} |
| `uaGovernorPssKb` | {'int': 7102} |
| `unrecognizedNodeProcesses` | {'int': 7102} |
| `unrecognizedNodePssKb` | {'int': 7102} |
| `webBotAuthPssKb` | {'int': 7102} |
| `windowRouterPssKb` | {'int': 7102} |
| `xfcePanelPssKb` | {'int': 7102} |
| `xvfbPssKb` | {'int': 7102} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1566} |
| `kind` | {'str': 1566} |
| `source` | {'str': 1566} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7102 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
