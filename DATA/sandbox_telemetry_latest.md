# sandbox_telemetry_parse — 2026-12-23 02:31:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8119733 lines=17620
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7920 |
| `process_role_sample` | 7920 |
| `store_fuse_start` | 1768 |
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
| `chromeBrowserPssKb` | {'int': 7920} |
| `chromeGpuPssKb` | {'int': 7920} |
| `chromeOtherPssKb` | {'int': 7920} |
| `chromeProcesses` | {'int': 7920} |
| `chromeProfiles` | {'int': 7920} |
| `chromeRendererMaxPssKb` | {'int': 7920} |
| `chromeRendererPssKb` | {'int': 7920} |
| `chromeRenderers` | {'int': 7920} |
| `chromeTabs` | {'int': 7920} |
| `chromeTabsProbedProfiles` | {'int': 7920} |
| `chromeUtilityPssKb` | {'int': 7920} |
| `desktopPssKb` | {'int': 7920} |
| `hostPssKb` | {'int': 7920} |
| `kind` | {'str': 7920} |
| `memAvailableKb` | {'int': 7920} |
| `memTotalKb` | {'int': 7920} |
| `otherPssKb` | {'int': 7920} |
| `processes` | {'int': 7920} |
| `pssFallbackProcesses` | {'int': 7920} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7920} |
| `boundedLogPssKb` | {'int': 7920} |
| `boxNodeOtherPssKb` | {'int': 7920} |
| `cookiePersistPssKb` | {'int': 7920} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7920} |
| `execDaemonWindowProcesses` | {'int': 7920} |
| `execDaemonWindowPssKb` | {'int': 7920} |
| `kind` | {'str': 7920} |
| `playwrightServerPssKb` | {'int': 7920} |
| `playwrightWorkerPssKb` | {'int': 7920} |
| `sandHostPssKb` | {'int': 7920} |
| `sessionSyncPssKb` | {'int': 7920} |
| `supervisorPssKb` | {'int': 7920} |
| `uaGovernorPssKb` | {'int': 7920} |
| `unrecognizedNodeProcesses` | {'int': 7920} |
| `unrecognizedNodePssKb` | {'int': 7920} |
| `webBotAuthPssKb` | {'int': 7920} |
| `windowRouterPssKb` | {'int': 7920} |
| `xfcePanelPssKb` | {'int': 7920} |
| `xvfbPssKb` | {'int': 7920} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1768} |
| `kind` | {'str': 1768} |
| `source` | {'str': 1768} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7920 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
