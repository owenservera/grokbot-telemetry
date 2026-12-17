# sandbox_telemetry_parse — 2026-12-17 09:35:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4608144 lines=10014
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4493 |
| `process_role_sample` | 4493 |
| `store_fuse_start` | 1018 |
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
| `chromeBrowserPssKb` | {'int': 4493} |
| `chromeGpuPssKb` | {'int': 4493} |
| `chromeOtherPssKb` | {'int': 4493} |
| `chromeProcesses` | {'int': 4493} |
| `chromeProfiles` | {'int': 4493} |
| `chromeRendererMaxPssKb` | {'int': 4493} |
| `chromeRendererPssKb` | {'int': 4493} |
| `chromeRenderers` | {'int': 4493} |
| `chromeTabs` | {'int': 4493} |
| `chromeTabsProbedProfiles` | {'int': 4493} |
| `chromeUtilityPssKb` | {'int': 4493} |
| `desktopPssKb` | {'int': 4493} |
| `hostPssKb` | {'int': 4493} |
| `kind` | {'str': 4493} |
| `memAvailableKb` | {'int': 4493} |
| `memTotalKb` | {'int': 4493} |
| `otherPssKb` | {'int': 4493} |
| `processes` | {'int': 4493} |
| `pssFallbackProcesses` | {'int': 4493} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4493} |
| `boundedLogPssKb` | {'int': 4493} |
| `boxNodeOtherPssKb` | {'int': 4493} |
| `cookiePersistPssKb` | {'int': 4493} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4493} |
| `execDaemonWindowProcesses` | {'int': 4493} |
| `execDaemonWindowPssKb` | {'int': 4493} |
| `kind` | {'str': 4493} |
| `playwrightServerPssKb` | {'int': 4493} |
| `playwrightWorkerPssKb` | {'int': 4493} |
| `sandHostPssKb` | {'int': 4493} |
| `sessionSyncPssKb` | {'int': 4493} |
| `supervisorPssKb` | {'int': 4493} |
| `uaGovernorPssKb` | {'int': 4493} |
| `unrecognizedNodeProcesses` | {'int': 4493} |
| `unrecognizedNodePssKb` | {'int': 4493} |
| `webBotAuthPssKb` | {'int': 4493} |
| `windowRouterPssKb` | {'int': 4493} |
| `xfcePanelPssKb` | {'int': 4493} |
| `xvfbPssKb` | {'int': 4493} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1018} |
| `kind` | {'str': 1018} |
| `source` | {'str': 1018} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4493 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
