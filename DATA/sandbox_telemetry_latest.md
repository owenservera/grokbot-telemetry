# sandbox_telemetry_parse — 2026-12-23 00:51:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8054838 lines=17478
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7857 |
| `process_role_sample` | 7857 |
| `store_fuse_start` | 1752 |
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
| `chromeBrowserPssKb` | {'int': 7857} |
| `chromeGpuPssKb` | {'int': 7857} |
| `chromeOtherPssKb` | {'int': 7857} |
| `chromeProcesses` | {'int': 7857} |
| `chromeProfiles` | {'int': 7857} |
| `chromeRendererMaxPssKb` | {'int': 7857} |
| `chromeRendererPssKb` | {'int': 7857} |
| `chromeRenderers` | {'int': 7857} |
| `chromeTabs` | {'int': 7857} |
| `chromeTabsProbedProfiles` | {'int': 7857} |
| `chromeUtilityPssKb` | {'int': 7857} |
| `desktopPssKb` | {'int': 7857} |
| `hostPssKb` | {'int': 7857} |
| `kind` | {'str': 7857} |
| `memAvailableKb` | {'int': 7857} |
| `memTotalKb` | {'int': 7857} |
| `otherPssKb` | {'int': 7857} |
| `processes` | {'int': 7857} |
| `pssFallbackProcesses` | {'int': 7857} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7857} |
| `boundedLogPssKb` | {'int': 7857} |
| `boxNodeOtherPssKb` | {'int': 7857} |
| `cookiePersistPssKb` | {'int': 7857} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7857} |
| `execDaemonWindowProcesses` | {'int': 7857} |
| `execDaemonWindowPssKb` | {'int': 7857} |
| `kind` | {'str': 7857} |
| `playwrightServerPssKb` | {'int': 7857} |
| `playwrightWorkerPssKb` | {'int': 7857} |
| `sandHostPssKb` | {'int': 7857} |
| `sessionSyncPssKb` | {'int': 7857} |
| `supervisorPssKb` | {'int': 7857} |
| `uaGovernorPssKb` | {'int': 7857} |
| `unrecognizedNodeProcesses` | {'int': 7857} |
| `unrecognizedNodePssKb` | {'int': 7857} |
| `webBotAuthPssKb` | {'int': 7857} |
| `windowRouterPssKb` | {'int': 7857} |
| `xfcePanelPssKb` | {'int': 7857} |
| `xvfbPssKb` | {'int': 7857} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1752} |
| `kind` | {'str': 1752} |
| `source` | {'str': 1752} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7857 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
