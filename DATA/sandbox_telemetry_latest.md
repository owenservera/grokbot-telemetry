# sandbox_telemetry_parse — 2026-12-22 10:58:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7492673 lines=16252
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7311 |
| `process_role_sample` | 7311 |
| `store_fuse_start` | 1618 |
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
| `chromeBrowserPssKb` | {'int': 7311} |
| `chromeGpuPssKb` | {'int': 7311} |
| `chromeOtherPssKb` | {'int': 7311} |
| `chromeProcesses` | {'int': 7311} |
| `chromeProfiles` | {'int': 7311} |
| `chromeRendererMaxPssKb` | {'int': 7311} |
| `chromeRendererPssKb` | {'int': 7311} |
| `chromeRenderers` | {'int': 7311} |
| `chromeTabs` | {'int': 7311} |
| `chromeTabsProbedProfiles` | {'int': 7311} |
| `chromeUtilityPssKb` | {'int': 7311} |
| `desktopPssKb` | {'int': 7311} |
| `hostPssKb` | {'int': 7311} |
| `kind` | {'str': 7311} |
| `memAvailableKb` | {'int': 7311} |
| `memTotalKb` | {'int': 7311} |
| `otherPssKb` | {'int': 7311} |
| `processes` | {'int': 7311} |
| `pssFallbackProcesses` | {'int': 7311} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7311} |
| `boundedLogPssKb` | {'int': 7311} |
| `boxNodeOtherPssKb` | {'int': 7311} |
| `cookiePersistPssKb` | {'int': 7311} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7311} |
| `execDaemonWindowProcesses` | {'int': 7311} |
| `execDaemonWindowPssKb` | {'int': 7311} |
| `kind` | {'str': 7311} |
| `playwrightServerPssKb` | {'int': 7311} |
| `playwrightWorkerPssKb` | {'int': 7311} |
| `sandHostPssKb` | {'int': 7311} |
| `sessionSyncPssKb` | {'int': 7311} |
| `supervisorPssKb` | {'int': 7311} |
| `uaGovernorPssKb` | {'int': 7311} |
| `unrecognizedNodeProcesses` | {'int': 7311} |
| `unrecognizedNodePssKb` | {'int': 7311} |
| `webBotAuthPssKb` | {'int': 7311} |
| `windowRouterPssKb` | {'int': 7311} |
| `xfcePanelPssKb` | {'int': 7311} |
| `xvfbPssKb` | {'int': 7311} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1618} |
| `kind` | {'str': 1618} |
| `source` | {'str': 1618} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7311 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
