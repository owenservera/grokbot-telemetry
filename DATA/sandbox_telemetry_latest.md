# sandbox_telemetry_parse — 2026-12-22 19:05:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7821936 lines=16968
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7631 |
| `process_role_sample` | 7631 |
| `store_fuse_start` | 1694 |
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
| `chromeBrowserPssKb` | {'int': 7631} |
| `chromeGpuPssKb` | {'int': 7631} |
| `chromeOtherPssKb` | {'int': 7631} |
| `chromeProcesses` | {'int': 7631} |
| `chromeProfiles` | {'int': 7631} |
| `chromeRendererMaxPssKb` | {'int': 7631} |
| `chromeRendererPssKb` | {'int': 7631} |
| `chromeRenderers` | {'int': 7631} |
| `chromeTabs` | {'int': 7631} |
| `chromeTabsProbedProfiles` | {'int': 7631} |
| `chromeUtilityPssKb` | {'int': 7631} |
| `desktopPssKb` | {'int': 7631} |
| `hostPssKb` | {'int': 7631} |
| `kind` | {'str': 7631} |
| `memAvailableKb` | {'int': 7631} |
| `memTotalKb` | {'int': 7631} |
| `otherPssKb` | {'int': 7631} |
| `processes` | {'int': 7631} |
| `pssFallbackProcesses` | {'int': 7631} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7631} |
| `boundedLogPssKb` | {'int': 7631} |
| `boxNodeOtherPssKb` | {'int': 7631} |
| `cookiePersistPssKb` | {'int': 7631} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7631} |
| `execDaemonWindowProcesses` | {'int': 7631} |
| `execDaemonWindowPssKb` | {'int': 7631} |
| `kind` | {'str': 7631} |
| `playwrightServerPssKb` | {'int': 7631} |
| `playwrightWorkerPssKb` | {'int': 7631} |
| `sandHostPssKb` | {'int': 7631} |
| `sessionSyncPssKb` | {'int': 7631} |
| `supervisorPssKb` | {'int': 7631} |
| `uaGovernorPssKb` | {'int': 7631} |
| `unrecognizedNodeProcesses` | {'int': 7631} |
| `unrecognizedNodePssKb` | {'int': 7631} |
| `webBotAuthPssKb` | {'int': 7631} |
| `windowRouterPssKb` | {'int': 7631} |
| `xfcePanelPssKb` | {'int': 7631} |
| `xvfbPssKb` | {'int': 7631} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1694} |
| `kind` | {'str': 1694} |
| `source` | {'str': 1694} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7631 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
