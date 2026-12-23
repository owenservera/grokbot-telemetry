# sandbox_telemetry_parse — 2026-12-23 03:19:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8154634 lines=17695
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7954 |
| `process_role_sample` | 7954 |
| `store_fuse_start` | 1775 |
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
| `chromeBrowserPssKb` | {'int': 7954} |
| `chromeGpuPssKb` | {'int': 7954} |
| `chromeOtherPssKb` | {'int': 7954} |
| `chromeProcesses` | {'int': 7954} |
| `chromeProfiles` | {'int': 7954} |
| `chromeRendererMaxPssKb` | {'int': 7954} |
| `chromeRendererPssKb` | {'int': 7954} |
| `chromeRenderers` | {'int': 7954} |
| `chromeTabs` | {'int': 7954} |
| `chromeTabsProbedProfiles` | {'int': 7954} |
| `chromeUtilityPssKb` | {'int': 7954} |
| `desktopPssKb` | {'int': 7954} |
| `hostPssKb` | {'int': 7954} |
| `kind` | {'str': 7954} |
| `memAvailableKb` | {'int': 7954} |
| `memTotalKb` | {'int': 7954} |
| `otherPssKb` | {'int': 7954} |
| `processes` | {'int': 7954} |
| `pssFallbackProcesses` | {'int': 7954} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7954} |
| `boundedLogPssKb` | {'int': 7954} |
| `boxNodeOtherPssKb` | {'int': 7954} |
| `cookiePersistPssKb` | {'int': 7954} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7954} |
| `execDaemonWindowProcesses` | {'int': 7954} |
| `execDaemonWindowPssKb` | {'int': 7954} |
| `kind` | {'str': 7954} |
| `playwrightServerPssKb` | {'int': 7954} |
| `playwrightWorkerPssKb` | {'int': 7954} |
| `sandHostPssKb` | {'int': 7954} |
| `sessionSyncPssKb` | {'int': 7954} |
| `supervisorPssKb` | {'int': 7954} |
| `uaGovernorPssKb` | {'int': 7954} |
| `unrecognizedNodeProcesses` | {'int': 7954} |
| `unrecognizedNodePssKb` | {'int': 7954} |
| `webBotAuthPssKb` | {'int': 7954} |
| `windowRouterPssKb` | {'int': 7954} |
| `xfcePanelPssKb` | {'int': 7954} |
| `xvfbPssKb` | {'int': 7954} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1775} |
| `kind` | {'str': 1775} |
| `source` | {'str': 1775} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7954 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
