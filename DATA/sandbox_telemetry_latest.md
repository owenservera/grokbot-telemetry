# sandbox_telemetry_parse — 2026-12-23 01:34:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8084757 lines=17544
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7886 |
| `process_role_sample` | 7886 |
| `store_fuse_start` | 1760 |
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
| `chromeBrowserPssKb` | {'int': 7886} |
| `chromeGpuPssKb` | {'int': 7886} |
| `chromeOtherPssKb` | {'int': 7886} |
| `chromeProcesses` | {'int': 7886} |
| `chromeProfiles` | {'int': 7886} |
| `chromeRendererMaxPssKb` | {'int': 7886} |
| `chromeRendererPssKb` | {'int': 7886} |
| `chromeRenderers` | {'int': 7886} |
| `chromeTabs` | {'int': 7886} |
| `chromeTabsProbedProfiles` | {'int': 7886} |
| `chromeUtilityPssKb` | {'int': 7886} |
| `desktopPssKb` | {'int': 7886} |
| `hostPssKb` | {'int': 7886} |
| `kind` | {'str': 7886} |
| `memAvailableKb` | {'int': 7886} |
| `memTotalKb` | {'int': 7886} |
| `otherPssKb` | {'int': 7886} |
| `processes` | {'int': 7886} |
| `pssFallbackProcesses` | {'int': 7886} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7886} |
| `boundedLogPssKb` | {'int': 7886} |
| `boxNodeOtherPssKb` | {'int': 7886} |
| `cookiePersistPssKb` | {'int': 7886} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7886} |
| `execDaemonWindowProcesses` | {'int': 7886} |
| `execDaemonWindowPssKb` | {'int': 7886} |
| `kind` | {'str': 7886} |
| `playwrightServerPssKb` | {'int': 7886} |
| `playwrightWorkerPssKb` | {'int': 7886} |
| `sandHostPssKb` | {'int': 7886} |
| `sessionSyncPssKb` | {'int': 7886} |
| `supervisorPssKb` | {'int': 7886} |
| `uaGovernorPssKb` | {'int': 7886} |
| `unrecognizedNodeProcesses` | {'int': 7886} |
| `unrecognizedNodePssKb` | {'int': 7886} |
| `webBotAuthPssKb` | {'int': 7886} |
| `windowRouterPssKb` | {'int': 7886} |
| `xfcePanelPssKb` | {'int': 7886} |
| `xvfbPssKb` | {'int': 7886} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1760} |
| `kind` | {'str': 1760} |
| `source` | {'str': 1760} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7886 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
