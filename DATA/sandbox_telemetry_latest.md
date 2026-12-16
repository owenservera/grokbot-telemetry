# sandbox_telemetry_parse — 2026-12-16 04:34:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3289275 lines=7197
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3207 |
| `process_role_sample` | 3207 |
| `store_fuse_start` | 773 |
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
| `chromeBrowserPssKb` | {'int': 3207} |
| `chromeGpuPssKb` | {'int': 3207} |
| `chromeOtherPssKb` | {'int': 3207} |
| `chromeProcesses` | {'int': 3207} |
| `chromeProfiles` | {'int': 3207} |
| `chromeRendererMaxPssKb` | {'int': 3207} |
| `chromeRendererPssKb` | {'int': 3207} |
| `chromeRenderers` | {'int': 3207} |
| `chromeTabs` | {'int': 3207} |
| `chromeTabsProbedProfiles` | {'int': 3207} |
| `chromeUtilityPssKb` | {'int': 3207} |
| `desktopPssKb` | {'int': 3207} |
| `hostPssKb` | {'int': 3207} |
| `kind` | {'str': 3207} |
| `memAvailableKb` | {'int': 3207} |
| `memTotalKb` | {'int': 3207} |
| `otherPssKb` | {'int': 3207} |
| `processes` | {'int': 3207} |
| `pssFallbackProcesses` | {'int': 3207} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3207} |
| `boundedLogPssKb` | {'int': 3207} |
| `boxNodeOtherPssKb` | {'int': 3207} |
| `cookiePersistPssKb` | {'int': 3207} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3207} |
| `execDaemonWindowProcesses` | {'int': 3207} |
| `execDaemonWindowPssKb` | {'int': 3207} |
| `kind` | {'str': 3207} |
| `playwrightServerPssKb` | {'int': 3207} |
| `playwrightWorkerPssKb` | {'int': 3207} |
| `sandHostPssKb` | {'int': 3207} |
| `sessionSyncPssKb` | {'int': 3207} |
| `supervisorPssKb` | {'int': 3207} |
| `uaGovernorPssKb` | {'int': 3207} |
| `unrecognizedNodeProcesses` | {'int': 3207} |
| `unrecognizedNodePssKb` | {'int': 3207} |
| `webBotAuthPssKb` | {'int': 3207} |
| `windowRouterPssKb` | {'int': 3207} |
| `xfcePanelPssKb` | {'int': 3207} |
| `xvfbPssKb` | {'int': 3207} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 773} |
| `kind` | {'str': 773} |
| `source` | {'str': 773} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3207 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
