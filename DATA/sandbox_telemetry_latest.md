# sandbox_telemetry_parse — 2026-12-16 06:34:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3365688 lines=7366
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3281 |
| `process_role_sample` | 3281 |
| `store_fuse_start` | 794 |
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
| `chromeBrowserPssKb` | {'int': 3281} |
| `chromeGpuPssKb` | {'int': 3281} |
| `chromeOtherPssKb` | {'int': 3281} |
| `chromeProcesses` | {'int': 3281} |
| `chromeProfiles` | {'int': 3281} |
| `chromeRendererMaxPssKb` | {'int': 3281} |
| `chromeRendererPssKb` | {'int': 3281} |
| `chromeRenderers` | {'int': 3281} |
| `chromeTabs` | {'int': 3281} |
| `chromeTabsProbedProfiles` | {'int': 3281} |
| `chromeUtilityPssKb` | {'int': 3281} |
| `desktopPssKb` | {'int': 3281} |
| `hostPssKb` | {'int': 3281} |
| `kind` | {'str': 3281} |
| `memAvailableKb` | {'int': 3281} |
| `memTotalKb` | {'int': 3281} |
| `otherPssKb` | {'int': 3281} |
| `processes` | {'int': 3281} |
| `pssFallbackProcesses` | {'int': 3281} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3281} |
| `boundedLogPssKb` | {'int': 3281} |
| `boxNodeOtherPssKb` | {'int': 3281} |
| `cookiePersistPssKb` | {'int': 3281} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3281} |
| `execDaemonWindowProcesses` | {'int': 3281} |
| `execDaemonWindowPssKb` | {'int': 3281} |
| `kind` | {'str': 3281} |
| `playwrightServerPssKb` | {'int': 3281} |
| `playwrightWorkerPssKb` | {'int': 3281} |
| `sandHostPssKb` | {'int': 3281} |
| `sessionSyncPssKb` | {'int': 3281} |
| `supervisorPssKb` | {'int': 3281} |
| `uaGovernorPssKb` | {'int': 3281} |
| `unrecognizedNodeProcesses` | {'int': 3281} |
| `unrecognizedNodePssKb` | {'int': 3281} |
| `webBotAuthPssKb` | {'int': 3281} |
| `windowRouterPssKb` | {'int': 3281} |
| `xfcePanelPssKb` | {'int': 3281} |
| `xvfbPssKb` | {'int': 3281} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 794} |
| `kind` | {'str': 794} |
| `source` | {'str': 794} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3281 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
