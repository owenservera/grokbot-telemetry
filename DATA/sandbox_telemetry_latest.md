# sandbox_telemetry_parse — 2026-12-14 18:26:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1818690 lines=4010
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1776 |
| `process_role_sample` | 1776 |
| `store_fuse_start` | 450 |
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
| `chromeBrowserPssKb` | {'int': 1776} |
| `chromeGpuPssKb` | {'int': 1776} |
| `chromeOtherPssKb` | {'int': 1776} |
| `chromeProcesses` | {'int': 1776} |
| `chromeProfiles` | {'int': 1776} |
| `chromeRendererMaxPssKb` | {'int': 1776} |
| `chromeRendererPssKb` | {'int': 1776} |
| `chromeRenderers` | {'int': 1776} |
| `chromeTabs` | {'int': 1776} |
| `chromeTabsProbedProfiles` | {'int': 1776} |
| `chromeUtilityPssKb` | {'int': 1776} |
| `desktopPssKb` | {'int': 1776} |
| `hostPssKb` | {'int': 1776} |
| `kind` | {'str': 1776} |
| `memAvailableKb` | {'int': 1776} |
| `memTotalKb` | {'int': 1776} |
| `otherPssKb` | {'int': 1776} |
| `processes` | {'int': 1776} |
| `pssFallbackProcesses` | {'int': 1776} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1776} |
| `boundedLogPssKb` | {'int': 1776} |
| `boxNodeOtherPssKb` | {'int': 1776} |
| `cookiePersistPssKb` | {'int': 1776} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1776} |
| `execDaemonWindowProcesses` | {'int': 1776} |
| `execDaemonWindowPssKb` | {'int': 1776} |
| `kind` | {'str': 1776} |
| `playwrightServerPssKb` | {'int': 1776} |
| `playwrightWorkerPssKb` | {'int': 1776} |
| `sandHostPssKb` | {'int': 1776} |
| `sessionSyncPssKb` | {'int': 1776} |
| `supervisorPssKb` | {'int': 1776} |
| `uaGovernorPssKb` | {'int': 1776} |
| `unrecognizedNodeProcesses` | {'int': 1776} |
| `unrecognizedNodePssKb` | {'int': 1776} |
| `webBotAuthPssKb` | {'int': 1776} |
| `windowRouterPssKb` | {'int': 1776} |
| `xfcePanelPssKb` | {'int': 1776} |
| `xvfbPssKb` | {'int': 1776} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 450} |
| `kind` | {'str': 450} |
| `source` | {'str': 450} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1776 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
