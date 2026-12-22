# sandbox_telemetry_parse — 2026-12-22 08:54:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7414477 lines=16082
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7235 |
| `process_role_sample` | 7235 |
| `store_fuse_start` | 1600 |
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
| `chromeBrowserPssKb` | {'int': 7235} |
| `chromeGpuPssKb` | {'int': 7235} |
| `chromeOtherPssKb` | {'int': 7235} |
| `chromeProcesses` | {'int': 7235} |
| `chromeProfiles` | {'int': 7235} |
| `chromeRendererMaxPssKb` | {'int': 7235} |
| `chromeRendererPssKb` | {'int': 7235} |
| `chromeRenderers` | {'int': 7235} |
| `chromeTabs` | {'int': 7235} |
| `chromeTabsProbedProfiles` | {'int': 7235} |
| `chromeUtilityPssKb` | {'int': 7235} |
| `desktopPssKb` | {'int': 7235} |
| `hostPssKb` | {'int': 7235} |
| `kind` | {'str': 7235} |
| `memAvailableKb` | {'int': 7235} |
| `memTotalKb` | {'int': 7235} |
| `otherPssKb` | {'int': 7235} |
| `processes` | {'int': 7235} |
| `pssFallbackProcesses` | {'int': 7235} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7235} |
| `boundedLogPssKb` | {'int': 7235} |
| `boxNodeOtherPssKb` | {'int': 7235} |
| `cookiePersistPssKb` | {'int': 7235} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7235} |
| `execDaemonWindowProcesses` | {'int': 7235} |
| `execDaemonWindowPssKb` | {'int': 7235} |
| `kind` | {'str': 7235} |
| `playwrightServerPssKb` | {'int': 7235} |
| `playwrightWorkerPssKb` | {'int': 7235} |
| `sandHostPssKb` | {'int': 7235} |
| `sessionSyncPssKb` | {'int': 7235} |
| `supervisorPssKb` | {'int': 7235} |
| `uaGovernorPssKb` | {'int': 7235} |
| `unrecognizedNodeProcesses` | {'int': 7235} |
| `unrecognizedNodePssKb` | {'int': 7235} |
| `webBotAuthPssKb` | {'int': 7235} |
| `windowRouterPssKb` | {'int': 7235} |
| `xfcePanelPssKb` | {'int': 7235} |
| `xvfbPssKb` | {'int': 7235} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1600} |
| `kind` | {'str': 1600} |
| `source` | {'str': 1600} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7235 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
