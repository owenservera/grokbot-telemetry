# sandbox_telemetry_parse — 2026-12-18 06:48:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5549171 lines=12039
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5411 |
| `process_role_sample` | 5411 |
| `store_fuse_start` | 1207 |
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
| `chromeBrowserPssKb` | {'int': 5411} |
| `chromeGpuPssKb` | {'int': 5411} |
| `chromeOtherPssKb` | {'int': 5411} |
| `chromeProcesses` | {'int': 5411} |
| `chromeProfiles` | {'int': 5411} |
| `chromeRendererMaxPssKb` | {'int': 5411} |
| `chromeRendererPssKb` | {'int': 5411} |
| `chromeRenderers` | {'int': 5411} |
| `chromeTabs` | {'int': 5411} |
| `chromeTabsProbedProfiles` | {'int': 5411} |
| `chromeUtilityPssKb` | {'int': 5411} |
| `desktopPssKb` | {'int': 5411} |
| `hostPssKb` | {'int': 5411} |
| `kind` | {'str': 5411} |
| `memAvailableKb` | {'int': 5411} |
| `memTotalKb` | {'int': 5411} |
| `otherPssKb` | {'int': 5411} |
| `processes` | {'int': 5411} |
| `pssFallbackProcesses` | {'int': 5411} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5411} |
| `boundedLogPssKb` | {'int': 5411} |
| `boxNodeOtherPssKb` | {'int': 5411} |
| `cookiePersistPssKb` | {'int': 5411} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5411} |
| `execDaemonWindowProcesses` | {'int': 5411} |
| `execDaemonWindowPssKb` | {'int': 5411} |
| `kind` | {'str': 5411} |
| `playwrightServerPssKb` | {'int': 5411} |
| `playwrightWorkerPssKb` | {'int': 5411} |
| `sandHostPssKb` | {'int': 5411} |
| `sessionSyncPssKb` | {'int': 5411} |
| `supervisorPssKb` | {'int': 5411} |
| `uaGovernorPssKb` | {'int': 5411} |
| `unrecognizedNodeProcesses` | {'int': 5411} |
| `unrecognizedNodePssKb` | {'int': 5411} |
| `webBotAuthPssKb` | {'int': 5411} |
| `windowRouterPssKb` | {'int': 5411} |
| `xfcePanelPssKb` | {'int': 5411} |
| `xvfbPssKb` | {'int': 5411} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1207} |
| `kind` | {'str': 1207} |
| `source` | {'str': 1207} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5411 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
