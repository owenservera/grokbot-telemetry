# sandbox_telemetry_parse — 2026-12-21 23:31:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7027000 lines=15234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6857 |
| `process_role_sample` | 6857 |
| `store_fuse_start` | 1508 |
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
| `chromeBrowserPssKb` | {'int': 6857} |
| `chromeGpuPssKb` | {'int': 6857} |
| `chromeOtherPssKb` | {'int': 6857} |
| `chromeProcesses` | {'int': 6857} |
| `chromeProfiles` | {'int': 6857} |
| `chromeRendererMaxPssKb` | {'int': 6857} |
| `chromeRendererPssKb` | {'int': 6857} |
| `chromeRenderers` | {'int': 6857} |
| `chromeTabs` | {'int': 6857} |
| `chromeTabsProbedProfiles` | {'int': 6857} |
| `chromeUtilityPssKb` | {'int': 6857} |
| `desktopPssKb` | {'int': 6857} |
| `hostPssKb` | {'int': 6857} |
| `kind` | {'str': 6857} |
| `memAvailableKb` | {'int': 6857} |
| `memTotalKb` | {'int': 6857} |
| `otherPssKb` | {'int': 6857} |
| `processes` | {'int': 6857} |
| `pssFallbackProcesses` | {'int': 6857} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6857} |
| `boundedLogPssKb` | {'int': 6857} |
| `boxNodeOtherPssKb` | {'int': 6857} |
| `cookiePersistPssKb` | {'int': 6857} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6857} |
| `execDaemonWindowProcesses` | {'int': 6857} |
| `execDaemonWindowPssKb` | {'int': 6857} |
| `kind` | {'str': 6857} |
| `playwrightServerPssKb` | {'int': 6857} |
| `playwrightWorkerPssKb` | {'int': 6857} |
| `sandHostPssKb` | {'int': 6857} |
| `sessionSyncPssKb` | {'int': 6857} |
| `supervisorPssKb` | {'int': 6857} |
| `uaGovernorPssKb` | {'int': 6857} |
| `unrecognizedNodeProcesses` | {'int': 6857} |
| `unrecognizedNodePssKb` | {'int': 6857} |
| `webBotAuthPssKb` | {'int': 6857} |
| `windowRouterPssKb` | {'int': 6857} |
| `xfcePanelPssKb` | {'int': 6857} |
| `xvfbPssKb` | {'int': 6857} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1508} |
| `kind` | {'str': 1508} |
| `source` | {'str': 1508} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6857 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
