# sandbox_telemetry_parse — 2026-12-22 22:09:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7943603 lines=17235
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7749 |
| `process_role_sample` | 7749 |
| `store_fuse_start` | 1725 |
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
| `chromeBrowserPssKb` | {'int': 7749} |
| `chromeGpuPssKb` | {'int': 7749} |
| `chromeOtherPssKb` | {'int': 7749} |
| `chromeProcesses` | {'int': 7749} |
| `chromeProfiles` | {'int': 7749} |
| `chromeRendererMaxPssKb` | {'int': 7749} |
| `chromeRendererPssKb` | {'int': 7749} |
| `chromeRenderers` | {'int': 7749} |
| `chromeTabs` | {'int': 7749} |
| `chromeTabsProbedProfiles` | {'int': 7749} |
| `chromeUtilityPssKb` | {'int': 7749} |
| `desktopPssKb` | {'int': 7749} |
| `hostPssKb` | {'int': 7749} |
| `kind` | {'str': 7749} |
| `memAvailableKb` | {'int': 7749} |
| `memTotalKb` | {'int': 7749} |
| `otherPssKb` | {'int': 7749} |
| `processes` | {'int': 7749} |
| `pssFallbackProcesses` | {'int': 7749} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7749} |
| `boundedLogPssKb` | {'int': 7749} |
| `boxNodeOtherPssKb` | {'int': 7749} |
| `cookiePersistPssKb` | {'int': 7749} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7749} |
| `execDaemonWindowProcesses` | {'int': 7749} |
| `execDaemonWindowPssKb` | {'int': 7749} |
| `kind` | {'str': 7749} |
| `playwrightServerPssKb` | {'int': 7749} |
| `playwrightWorkerPssKb` | {'int': 7749} |
| `sandHostPssKb` | {'int': 7749} |
| `sessionSyncPssKb` | {'int': 7749} |
| `supervisorPssKb` | {'int': 7749} |
| `uaGovernorPssKb` | {'int': 7749} |
| `unrecognizedNodeProcesses` | {'int': 7749} |
| `unrecognizedNodePssKb` | {'int': 7749} |
| `webBotAuthPssKb` | {'int': 7749} |
| `windowRouterPssKb` | {'int': 7749} |
| `xfcePanelPssKb` | {'int': 7749} |
| `xvfbPssKb` | {'int': 7749} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1725} |
| `kind` | {'str': 1725} |
| `source` | {'str': 1725} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7749 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
