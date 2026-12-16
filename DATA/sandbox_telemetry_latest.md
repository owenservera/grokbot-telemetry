# sandbox_telemetry_parse — 2026-12-16 15:41:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3770565 lines=8228
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3676 |
| `process_role_sample` | 3676 |
| `store_fuse_start` | 866 |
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
| `chromeBrowserPssKb` | {'int': 3676} |
| `chromeGpuPssKb` | {'int': 3676} |
| `chromeOtherPssKb` | {'int': 3676} |
| `chromeProcesses` | {'int': 3676} |
| `chromeProfiles` | {'int': 3676} |
| `chromeRendererMaxPssKb` | {'int': 3676} |
| `chromeRendererPssKb` | {'int': 3676} |
| `chromeRenderers` | {'int': 3676} |
| `chromeTabs` | {'int': 3676} |
| `chromeTabsProbedProfiles` | {'int': 3676} |
| `chromeUtilityPssKb` | {'int': 3676} |
| `desktopPssKb` | {'int': 3676} |
| `hostPssKb` | {'int': 3676} |
| `kind` | {'str': 3676} |
| `memAvailableKb` | {'int': 3676} |
| `memTotalKb` | {'int': 3676} |
| `otherPssKb` | {'int': 3676} |
| `processes` | {'int': 3676} |
| `pssFallbackProcesses` | {'int': 3676} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3676} |
| `boundedLogPssKb` | {'int': 3676} |
| `boxNodeOtherPssKb` | {'int': 3676} |
| `cookiePersistPssKb` | {'int': 3676} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3676} |
| `execDaemonWindowProcesses` | {'int': 3676} |
| `execDaemonWindowPssKb` | {'int': 3676} |
| `kind` | {'str': 3676} |
| `playwrightServerPssKb` | {'int': 3676} |
| `playwrightWorkerPssKb` | {'int': 3676} |
| `sandHostPssKb` | {'int': 3676} |
| `sessionSyncPssKb` | {'int': 3676} |
| `supervisorPssKb` | {'int': 3676} |
| `uaGovernorPssKb` | {'int': 3676} |
| `unrecognizedNodeProcesses` | {'int': 3676} |
| `unrecognizedNodePssKb` | {'int': 3676} |
| `webBotAuthPssKb` | {'int': 3676} |
| `windowRouterPssKb` | {'int': 3676} |
| `xfcePanelPssKb` | {'int': 3676} |
| `xvfbPssKb` | {'int': 3676} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 866} |
| `kind` | {'str': 866} |
| `source` | {'str': 866} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3676 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
