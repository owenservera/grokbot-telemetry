# sandbox_telemetry_parse — 2026-12-23 03:31:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8165765 lines=17717
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7965 |
| `process_role_sample` | 7965 |
| `store_fuse_start` | 1775 |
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
| `chromeBrowserPssKb` | {'int': 7965} |
| `chromeGpuPssKb` | {'int': 7965} |
| `chromeOtherPssKb` | {'int': 7965} |
| `chromeProcesses` | {'int': 7965} |
| `chromeProfiles` | {'int': 7965} |
| `chromeRendererMaxPssKb` | {'int': 7965} |
| `chromeRendererPssKb` | {'int': 7965} |
| `chromeRenderers` | {'int': 7965} |
| `chromeTabs` | {'int': 7965} |
| `chromeTabsProbedProfiles` | {'int': 7965} |
| `chromeUtilityPssKb` | {'int': 7965} |
| `desktopPssKb` | {'int': 7965} |
| `hostPssKb` | {'int': 7965} |
| `kind` | {'str': 7965} |
| `memAvailableKb` | {'int': 7965} |
| `memTotalKb` | {'int': 7965} |
| `otherPssKb` | {'int': 7965} |
| `processes` | {'int': 7965} |
| `pssFallbackProcesses` | {'int': 7965} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7965} |
| `boundedLogPssKb` | {'int': 7965} |
| `boxNodeOtherPssKb` | {'int': 7965} |
| `cookiePersistPssKb` | {'int': 7965} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7965} |
| `execDaemonWindowProcesses` | {'int': 7965} |
| `execDaemonWindowPssKb` | {'int': 7965} |
| `kind` | {'str': 7965} |
| `playwrightServerPssKb` | {'int': 7965} |
| `playwrightWorkerPssKb` | {'int': 7965} |
| `sandHostPssKb` | {'int': 7965} |
| `sessionSyncPssKb` | {'int': 7965} |
| `supervisorPssKb` | {'int': 7965} |
| `uaGovernorPssKb` | {'int': 7965} |
| `unrecognizedNodeProcesses` | {'int': 7965} |
| `unrecognizedNodePssKb` | {'int': 7965} |
| `webBotAuthPssKb` | {'int': 7965} |
| `windowRouterPssKb` | {'int': 7965} |
| `xfcePanelPssKb` | {'int': 7965} |
| `xvfbPssKb` | {'int': 7965} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1775} |
| `kind` | {'str': 1775} |
| `source` | {'str': 1775} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7965 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
