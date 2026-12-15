# sandbox_telemetry_parse — 2026-12-15 10:16:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2484645 lines=5457
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2424 |
| `process_role_sample` | 2424 |
| `store_fuse_start` | 601 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2424} |
| `chromeGpuPssKb` | {'int': 2424} |
| `chromeOtherPssKb` | {'int': 2424} |
| `chromeProcesses` | {'int': 2424} |
| `chromeProfiles` | {'int': 2424} |
| `chromeRendererMaxPssKb` | {'int': 2424} |
| `chromeRendererPssKb` | {'int': 2424} |
| `chromeRenderers` | {'int': 2424} |
| `chromeTabs` | {'int': 2424} |
| `chromeTabsProbedProfiles` | {'int': 2424} |
| `chromeUtilityPssKb` | {'int': 2424} |
| `desktopPssKb` | {'int': 2424} |
| `hostPssKb` | {'int': 2424} |
| `kind` | {'str': 2424} |
| `memAvailableKb` | {'int': 2424} |
| `memTotalKb` | {'int': 2424} |
| `otherPssKb` | {'int': 2424} |
| `processes` | {'int': 2424} |
| `pssFallbackProcesses` | {'int': 2424} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2424} |
| `boundedLogPssKb` | {'int': 2424} |
| `boxNodeOtherPssKb` | {'int': 2424} |
| `cookiePersistPssKb` | {'int': 2424} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2424} |
| `execDaemonWindowProcesses` | {'int': 2424} |
| `execDaemonWindowPssKb` | {'int': 2424} |
| `kind` | {'str': 2424} |
| `playwrightServerPssKb` | {'int': 2424} |
| `playwrightWorkerPssKb` | {'int': 2424} |
| `sandHostPssKb` | {'int': 2424} |
| `sessionSyncPssKb` | {'int': 2424} |
| `supervisorPssKb` | {'int': 2424} |
| `uaGovernorPssKb` | {'int': 2424} |
| `unrecognizedNodeProcesses` | {'int': 2424} |
| `unrecognizedNodePssKb` | {'int': 2424} |
| `webBotAuthPssKb` | {'int': 2424} |
| `windowRouterPssKb` | {'int': 2424} |
| `xfcePanelPssKb` | {'int': 2424} |
| `xvfbPssKb` | {'int': 2424} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 601} |
| `kind` | {'str': 601} |
| `source` | {'str': 601} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2424 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
