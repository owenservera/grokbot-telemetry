# sandbox_telemetry_parse — 2026-12-17 22:42:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5192507 lines=11274
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5062 |
| `process_role_sample` | 5062 |
| `store_fuse_start` | 1140 |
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
| `chromeBrowserPssKb` | {'int': 5062} |
| `chromeGpuPssKb` | {'int': 5062} |
| `chromeOtherPssKb` | {'int': 5062} |
| `chromeProcesses` | {'int': 5062} |
| `chromeProfiles` | {'int': 5062} |
| `chromeRendererMaxPssKb` | {'int': 5062} |
| `chromeRendererPssKb` | {'int': 5062} |
| `chromeRenderers` | {'int': 5062} |
| `chromeTabs` | {'int': 5062} |
| `chromeTabsProbedProfiles` | {'int': 5062} |
| `chromeUtilityPssKb` | {'int': 5062} |
| `desktopPssKb` | {'int': 5062} |
| `hostPssKb` | {'int': 5062} |
| `kind` | {'str': 5062} |
| `memAvailableKb` | {'int': 5062} |
| `memTotalKb` | {'int': 5062} |
| `otherPssKb` | {'int': 5062} |
| `processes` | {'int': 5062} |
| `pssFallbackProcesses` | {'int': 5062} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5062} |
| `boundedLogPssKb` | {'int': 5062} |
| `boxNodeOtherPssKb` | {'int': 5062} |
| `cookiePersistPssKb` | {'int': 5062} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5062} |
| `execDaemonWindowProcesses` | {'int': 5062} |
| `execDaemonWindowPssKb` | {'int': 5062} |
| `kind` | {'str': 5062} |
| `playwrightServerPssKb` | {'int': 5062} |
| `playwrightWorkerPssKb` | {'int': 5062} |
| `sandHostPssKb` | {'int': 5062} |
| `sessionSyncPssKb` | {'int': 5062} |
| `supervisorPssKb` | {'int': 5062} |
| `uaGovernorPssKb` | {'int': 5062} |
| `unrecognizedNodeProcesses` | {'int': 5062} |
| `unrecognizedNodePssKb` | {'int': 5062} |
| `webBotAuthPssKb` | {'int': 5062} |
| `windowRouterPssKb` | {'int': 5062} |
| `xfcePanelPssKb` | {'int': 5062} |
| `xvfbPssKb` | {'int': 5062} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1140} |
| `kind` | {'str': 1140} |
| `source` | {'str': 1140} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5062 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
