# sandbox_telemetry_parse — 2026-12-17 05:12:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4388032 lines=9548
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4278 |
| `process_role_sample` | 4278 |
| `store_fuse_start` | 982 |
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
| `chromeBrowserPssKb` | {'int': 4278} |
| `chromeGpuPssKb` | {'int': 4278} |
| `chromeOtherPssKb` | {'int': 4278} |
| `chromeProcesses` | {'int': 4278} |
| `chromeProfiles` | {'int': 4278} |
| `chromeRendererMaxPssKb` | {'int': 4278} |
| `chromeRendererPssKb` | {'int': 4278} |
| `chromeRenderers` | {'int': 4278} |
| `chromeTabs` | {'int': 4278} |
| `chromeTabsProbedProfiles` | {'int': 4278} |
| `chromeUtilityPssKb` | {'int': 4278} |
| `desktopPssKb` | {'int': 4278} |
| `hostPssKb` | {'int': 4278} |
| `kind` | {'str': 4278} |
| `memAvailableKb` | {'int': 4278} |
| `memTotalKb` | {'int': 4278} |
| `otherPssKb` | {'int': 4278} |
| `processes` | {'int': 4278} |
| `pssFallbackProcesses` | {'int': 4278} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4278} |
| `boundedLogPssKb` | {'int': 4278} |
| `boxNodeOtherPssKb` | {'int': 4278} |
| `cookiePersistPssKb` | {'int': 4278} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4278} |
| `execDaemonWindowProcesses` | {'int': 4278} |
| `execDaemonWindowPssKb` | {'int': 4278} |
| `kind` | {'str': 4278} |
| `playwrightServerPssKb` | {'int': 4278} |
| `playwrightWorkerPssKb` | {'int': 4278} |
| `sandHostPssKb` | {'int': 4278} |
| `sessionSyncPssKb` | {'int': 4278} |
| `supervisorPssKb` | {'int': 4278} |
| `uaGovernorPssKb` | {'int': 4278} |
| `unrecognizedNodeProcesses` | {'int': 4278} |
| `unrecognizedNodePssKb` | {'int': 4278} |
| `webBotAuthPssKb` | {'int': 4278} |
| `windowRouterPssKb` | {'int': 4278} |
| `xfcePanelPssKb` | {'int': 4278} |
| `xvfbPssKb` | {'int': 4278} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 982} |
| `kind` | {'str': 982} |
| `source` | {'str': 982} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4278 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
