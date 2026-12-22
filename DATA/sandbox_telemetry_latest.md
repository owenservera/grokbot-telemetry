# sandbox_telemetry_parse — 2026-12-22 22:58:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7970571 lines=17296
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7775 |
| `process_role_sample` | 7775 |
| `store_fuse_start` | 1734 |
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
| `chromeBrowserPssKb` | {'int': 7775} |
| `chromeGpuPssKb` | {'int': 7775} |
| `chromeOtherPssKb` | {'int': 7775} |
| `chromeProcesses` | {'int': 7775} |
| `chromeProfiles` | {'int': 7775} |
| `chromeRendererMaxPssKb` | {'int': 7775} |
| `chromeRendererPssKb` | {'int': 7775} |
| `chromeRenderers` | {'int': 7775} |
| `chromeTabs` | {'int': 7775} |
| `chromeTabsProbedProfiles` | {'int': 7775} |
| `chromeUtilityPssKb` | {'int': 7775} |
| `desktopPssKb` | {'int': 7775} |
| `hostPssKb` | {'int': 7775} |
| `kind` | {'str': 7775} |
| `memAvailableKb` | {'int': 7775} |
| `memTotalKb` | {'int': 7775} |
| `otherPssKb` | {'int': 7775} |
| `processes` | {'int': 7775} |
| `pssFallbackProcesses` | {'int': 7775} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7775} |
| `boundedLogPssKb` | {'int': 7775} |
| `boxNodeOtherPssKb` | {'int': 7775} |
| `cookiePersistPssKb` | {'int': 7775} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7775} |
| `execDaemonWindowProcesses` | {'int': 7775} |
| `execDaemonWindowPssKb` | {'int': 7775} |
| `kind` | {'str': 7775} |
| `playwrightServerPssKb` | {'int': 7775} |
| `playwrightWorkerPssKb` | {'int': 7775} |
| `sandHostPssKb` | {'int': 7775} |
| `sessionSyncPssKb` | {'int': 7775} |
| `supervisorPssKb` | {'int': 7775} |
| `uaGovernorPssKb` | {'int': 7775} |
| `unrecognizedNodeProcesses` | {'int': 7775} |
| `unrecognizedNodePssKb` | {'int': 7775} |
| `webBotAuthPssKb` | {'int': 7775} |
| `windowRouterPssKb` | {'int': 7775} |
| `xfcePanelPssKb` | {'int': 7775} |
| `xvfbPssKb` | {'int': 7775} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1734} |
| `kind` | {'str': 1734} |
| `source` | {'str': 1734} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7775 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
