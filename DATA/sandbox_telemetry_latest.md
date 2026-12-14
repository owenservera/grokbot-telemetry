# sandbox_telemetry_parse — 2026-12-14 17:13:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1768277 lines=3900
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1727 |
| `process_role_sample` | 1727 |
| `store_fuse_start` | 438 |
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
| `chromeBrowserPssKb` | {'int': 1727} |
| `chromeGpuPssKb` | {'int': 1727} |
| `chromeOtherPssKb` | {'int': 1727} |
| `chromeProcesses` | {'int': 1727} |
| `chromeProfiles` | {'int': 1727} |
| `chromeRendererMaxPssKb` | {'int': 1727} |
| `chromeRendererPssKb` | {'int': 1727} |
| `chromeRenderers` | {'int': 1727} |
| `chromeTabs` | {'int': 1727} |
| `chromeTabsProbedProfiles` | {'int': 1727} |
| `chromeUtilityPssKb` | {'int': 1727} |
| `desktopPssKb` | {'int': 1727} |
| `hostPssKb` | {'int': 1727} |
| `kind` | {'str': 1727} |
| `memAvailableKb` | {'int': 1727} |
| `memTotalKb` | {'int': 1727} |
| `otherPssKb` | {'int': 1727} |
| `processes` | {'int': 1727} |
| `pssFallbackProcesses` | {'int': 1727} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1727} |
| `boundedLogPssKb` | {'int': 1727} |
| `boxNodeOtherPssKb` | {'int': 1727} |
| `cookiePersistPssKb` | {'int': 1727} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1727} |
| `execDaemonWindowProcesses` | {'int': 1727} |
| `execDaemonWindowPssKb` | {'int': 1727} |
| `kind` | {'str': 1727} |
| `playwrightServerPssKb` | {'int': 1727} |
| `playwrightWorkerPssKb` | {'int': 1727} |
| `sandHostPssKb` | {'int': 1727} |
| `sessionSyncPssKb` | {'int': 1727} |
| `supervisorPssKb` | {'int': 1727} |
| `uaGovernorPssKb` | {'int': 1727} |
| `unrecognizedNodeProcesses` | {'int': 1727} |
| `unrecognizedNodePssKb` | {'int': 1727} |
| `webBotAuthPssKb` | {'int': 1727} |
| `windowRouterPssKb` | {'int': 1727} |
| `xfcePanelPssKb` | {'int': 1727} |
| `xvfbPssKb` | {'int': 1727} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 438} |
| `kind` | {'str': 438} |
| `source` | {'str': 438} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1727 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
