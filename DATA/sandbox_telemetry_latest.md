# sandbox_telemetry_parse — 2026-12-22 13:42:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7606869 lines=16500
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7422 |
| `process_role_sample` | 7422 |
| `store_fuse_start` | 1644 |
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
| `chromeBrowserPssKb` | {'int': 7422} |
| `chromeGpuPssKb` | {'int': 7422} |
| `chromeOtherPssKb` | {'int': 7422} |
| `chromeProcesses` | {'int': 7422} |
| `chromeProfiles` | {'int': 7422} |
| `chromeRendererMaxPssKb` | {'int': 7422} |
| `chromeRendererPssKb` | {'int': 7422} |
| `chromeRenderers` | {'int': 7422} |
| `chromeTabs` | {'int': 7422} |
| `chromeTabsProbedProfiles` | {'int': 7422} |
| `chromeUtilityPssKb` | {'int': 7422} |
| `desktopPssKb` | {'int': 7422} |
| `hostPssKb` | {'int': 7422} |
| `kind` | {'str': 7422} |
| `memAvailableKb` | {'int': 7422} |
| `memTotalKb` | {'int': 7422} |
| `otherPssKb` | {'int': 7422} |
| `processes` | {'int': 7422} |
| `pssFallbackProcesses` | {'int': 7422} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7422} |
| `boundedLogPssKb` | {'int': 7422} |
| `boxNodeOtherPssKb` | {'int': 7422} |
| `cookiePersistPssKb` | {'int': 7422} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7422} |
| `execDaemonWindowProcesses` | {'int': 7422} |
| `execDaemonWindowPssKb` | {'int': 7422} |
| `kind` | {'str': 7422} |
| `playwrightServerPssKb` | {'int': 7422} |
| `playwrightWorkerPssKb` | {'int': 7422} |
| `sandHostPssKb` | {'int': 7422} |
| `sessionSyncPssKb` | {'int': 7422} |
| `supervisorPssKb` | {'int': 7422} |
| `uaGovernorPssKb` | {'int': 7422} |
| `unrecognizedNodeProcesses` | {'int': 7422} |
| `unrecognizedNodePssKb` | {'int': 7422} |
| `webBotAuthPssKb` | {'int': 7422} |
| `windowRouterPssKb` | {'int': 7422} |
| `xfcePanelPssKb` | {'int': 7422} |
| `xvfbPssKb` | {'int': 7422} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1644} |
| `kind` | {'str': 1644} |
| `source` | {'str': 1644} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7422 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
