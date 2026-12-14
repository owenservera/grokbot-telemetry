# sandbox_telemetry_parse — 2026-12-14 15:32:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1692404 lines=3738
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1653 |
| `process_role_sample` | 1653 |
| `store_fuse_start` | 424 |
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
| `chromeBrowserPssKb` | {'int': 1653} |
| `chromeGpuPssKb` | {'int': 1653} |
| `chromeOtherPssKb` | {'int': 1653} |
| `chromeProcesses` | {'int': 1653} |
| `chromeProfiles` | {'int': 1653} |
| `chromeRendererMaxPssKb` | {'int': 1653} |
| `chromeRendererPssKb` | {'int': 1653} |
| `chromeRenderers` | {'int': 1653} |
| `chromeTabs` | {'int': 1653} |
| `chromeTabsProbedProfiles` | {'int': 1653} |
| `chromeUtilityPssKb` | {'int': 1653} |
| `desktopPssKb` | {'int': 1653} |
| `hostPssKb` | {'int': 1653} |
| `kind` | {'str': 1653} |
| `memAvailableKb` | {'int': 1653} |
| `memTotalKb` | {'int': 1653} |
| `otherPssKb` | {'int': 1653} |
| `processes` | {'int': 1653} |
| `pssFallbackProcesses` | {'int': 1653} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1653} |
| `boundedLogPssKb` | {'int': 1653} |
| `boxNodeOtherPssKb` | {'int': 1653} |
| `cookiePersistPssKb` | {'int': 1653} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1653} |
| `execDaemonWindowProcesses` | {'int': 1653} |
| `execDaemonWindowPssKb` | {'int': 1653} |
| `kind` | {'str': 1653} |
| `playwrightServerPssKb` | {'int': 1653} |
| `playwrightWorkerPssKb` | {'int': 1653} |
| `sandHostPssKb` | {'int': 1653} |
| `sessionSyncPssKb` | {'int': 1653} |
| `supervisorPssKb` | {'int': 1653} |
| `uaGovernorPssKb` | {'int': 1653} |
| `unrecognizedNodeProcesses` | {'int': 1653} |
| `unrecognizedNodePssKb` | {'int': 1653} |
| `webBotAuthPssKb` | {'int': 1653} |
| `windowRouterPssKb` | {'int': 1653} |
| `xfcePanelPssKb` | {'int': 1653} |
| `xvfbPssKb` | {'int': 1653} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 424} |
| `kind` | {'str': 424} |
| `source` | {'str': 424} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1653 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
