# sandbox_telemetry_parse — 2026-12-22 19:53:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7852880 lines=17036
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7661 |
| `process_role_sample` | 7661 |
| `store_fuse_start` | 1702 |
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
| `chromeBrowserPssKb` | {'int': 7661} |
| `chromeGpuPssKb` | {'int': 7661} |
| `chromeOtherPssKb` | {'int': 7661} |
| `chromeProcesses` | {'int': 7661} |
| `chromeProfiles` | {'int': 7661} |
| `chromeRendererMaxPssKb` | {'int': 7661} |
| `chromeRendererPssKb` | {'int': 7661} |
| `chromeRenderers` | {'int': 7661} |
| `chromeTabs` | {'int': 7661} |
| `chromeTabsProbedProfiles` | {'int': 7661} |
| `chromeUtilityPssKb` | {'int': 7661} |
| `desktopPssKb` | {'int': 7661} |
| `hostPssKb` | {'int': 7661} |
| `kind` | {'str': 7661} |
| `memAvailableKb` | {'int': 7661} |
| `memTotalKb` | {'int': 7661} |
| `otherPssKb` | {'int': 7661} |
| `processes` | {'int': 7661} |
| `pssFallbackProcesses` | {'int': 7661} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7661} |
| `boundedLogPssKb` | {'int': 7661} |
| `boxNodeOtherPssKb` | {'int': 7661} |
| `cookiePersistPssKb` | {'int': 7661} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7661} |
| `execDaemonWindowProcesses` | {'int': 7661} |
| `execDaemonWindowPssKb` | {'int': 7661} |
| `kind` | {'str': 7661} |
| `playwrightServerPssKb` | {'int': 7661} |
| `playwrightWorkerPssKb` | {'int': 7661} |
| `sandHostPssKb` | {'int': 7661} |
| `sessionSyncPssKb` | {'int': 7661} |
| `supervisorPssKb` | {'int': 7661} |
| `uaGovernorPssKb` | {'int': 7661} |
| `unrecognizedNodeProcesses` | {'int': 7661} |
| `unrecognizedNodePssKb` | {'int': 7661} |
| `webBotAuthPssKb` | {'int': 7661} |
| `windowRouterPssKb` | {'int': 7661} |
| `xfcePanelPssKb` | {'int': 7661} |
| `xvfbPssKb` | {'int': 7661} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1702} |
| `kind` | {'str': 1702} |
| `source` | {'str': 1702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7661 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
