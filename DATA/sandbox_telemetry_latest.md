# sandbox_telemetry_parse — 2026-12-18 02:04:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5340768 lines=11588
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5207 |
| `process_role_sample` | 5207 |
| `store_fuse_start` | 1164 |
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
| `chromeBrowserPssKb` | {'int': 5207} |
| `chromeGpuPssKb` | {'int': 5207} |
| `chromeOtherPssKb` | {'int': 5207} |
| `chromeProcesses` | {'int': 5207} |
| `chromeProfiles` | {'int': 5207} |
| `chromeRendererMaxPssKb` | {'int': 5207} |
| `chromeRendererPssKb` | {'int': 5207} |
| `chromeRenderers` | {'int': 5207} |
| `chromeTabs` | {'int': 5207} |
| `chromeTabsProbedProfiles` | {'int': 5207} |
| `chromeUtilityPssKb` | {'int': 5207} |
| `desktopPssKb` | {'int': 5207} |
| `hostPssKb` | {'int': 5207} |
| `kind` | {'str': 5207} |
| `memAvailableKb` | {'int': 5207} |
| `memTotalKb` | {'int': 5207} |
| `otherPssKb` | {'int': 5207} |
| `processes` | {'int': 5207} |
| `pssFallbackProcesses` | {'int': 5207} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5207} |
| `boundedLogPssKb` | {'int': 5207} |
| `boxNodeOtherPssKb` | {'int': 5207} |
| `cookiePersistPssKb` | {'int': 5207} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5207} |
| `execDaemonWindowProcesses` | {'int': 5207} |
| `execDaemonWindowPssKb` | {'int': 5207} |
| `kind` | {'str': 5207} |
| `playwrightServerPssKb` | {'int': 5207} |
| `playwrightWorkerPssKb` | {'int': 5207} |
| `sandHostPssKb` | {'int': 5207} |
| `sessionSyncPssKb` | {'int': 5207} |
| `supervisorPssKb` | {'int': 5207} |
| `uaGovernorPssKb` | {'int': 5207} |
| `unrecognizedNodeProcesses` | {'int': 5207} |
| `unrecognizedNodePssKb` | {'int': 5207} |
| `webBotAuthPssKb` | {'int': 5207} |
| `windowRouterPssKb` | {'int': 5207} |
| `xfcePanelPssKb` | {'int': 5207} |
| `xvfbPssKb` | {'int': 5207} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1164} |
| `kind` | {'str': 1164} |
| `source` | {'str': 1164} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5207 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
