# sandbox_telemetry_parse — 2026-12-21 19:33:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6842771 lines=14843
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6676 |
| `process_role_sample` | 6676 |
| `store_fuse_start` | 1479 |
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
| `chromeBrowserPssKb` | {'int': 6676} |
| `chromeGpuPssKb` | {'int': 6676} |
| `chromeOtherPssKb` | {'int': 6676} |
| `chromeProcesses` | {'int': 6676} |
| `chromeProfiles` | {'int': 6676} |
| `chromeRendererMaxPssKb` | {'int': 6676} |
| `chromeRendererPssKb` | {'int': 6676} |
| `chromeRenderers` | {'int': 6676} |
| `chromeTabs` | {'int': 6676} |
| `chromeTabsProbedProfiles` | {'int': 6676} |
| `chromeUtilityPssKb` | {'int': 6676} |
| `desktopPssKb` | {'int': 6676} |
| `hostPssKb` | {'int': 6676} |
| `kind` | {'str': 6676} |
| `memAvailableKb` | {'int': 6676} |
| `memTotalKb` | {'int': 6676} |
| `otherPssKb` | {'int': 6676} |
| `processes` | {'int': 6676} |
| `pssFallbackProcesses` | {'int': 6676} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6676} |
| `boundedLogPssKb` | {'int': 6676} |
| `boxNodeOtherPssKb` | {'int': 6676} |
| `cookiePersistPssKb` | {'int': 6676} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6676} |
| `execDaemonWindowProcesses` | {'int': 6676} |
| `execDaemonWindowPssKb` | {'int': 6676} |
| `kind` | {'str': 6676} |
| `playwrightServerPssKb` | {'int': 6676} |
| `playwrightWorkerPssKb` | {'int': 6676} |
| `sandHostPssKb` | {'int': 6676} |
| `sessionSyncPssKb` | {'int': 6676} |
| `supervisorPssKb` | {'int': 6676} |
| `uaGovernorPssKb` | {'int': 6676} |
| `unrecognizedNodeProcesses` | {'int': 6676} |
| `unrecognizedNodePssKb` | {'int': 6676} |
| `webBotAuthPssKb` | {'int': 6676} |
| `windowRouterPssKb` | {'int': 6676} |
| `xfcePanelPssKb` | {'int': 6676} |
| `xvfbPssKb` | {'int': 6676} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1479} |
| `kind` | {'str': 1479} |
| `source` | {'str': 1479} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6676 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
